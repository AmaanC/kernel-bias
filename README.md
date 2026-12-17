# kernel-bias: one extra reference overflows a page's refcount in gve

On Google Cloud VMs, the Linux driver for the virtual NIC (`gve`, the driver
for gVNIC) kept every receive page one reference away from overflow. The
kernel counts the users of each page of memory in a refcount. To avoid
touching that counter for every packet, gve took `INT_MAX` references on
each receive page up front, the largest value the counter holds. The first
extra reference anyone else took on a fresh page wrapped the count negative.

`splice()`, the system call proxies use to relay TCP data without copying
it, takes exactly that reference. Proxies that relay with it, such as Go's
`io.Copy` and HAProxy with its splice options, cut connections short, and on
some machine types the driver reset the NIC.

The CVE record lists 5.14, released in 2021, as the first affected kernel.
The fix is two patches, in
mainline since 7.4-rc4 and in the 7.3.8 and 6.18.67 stable kernels. The
kernel's CVE team assigned
[CVE-2026-143594](https://www.cve.org/CVERecord?id=CVE-2026-143594) to the
fix and
[CVE-2026-143593](https://www.cve.org/CVERecord?id=CVE-2026-143593) to its
companion patch. This repository holds a reproducer, the patches as mailed,
the stable backports, and a walk through the code.

[1. Reproduce](#1-reproduce) ·
[2. Upstream status](#2-upstream-status) ·
[3. The bug and the fix, in short](#3-the-bug-and-the-fix-in-short) ·
[4. What's here](#4-whats-here) · [5. Details](#5-details) ·
[6. Thanks](#6-thanks)

## 1. Reproduce

About five minutes on a new VM. Debian 13's 6.12 kernel had the bug when
this was written (8 December 2026), so nothing needs to be built. The fix
is in 6.12.122, released on 14 December 2026; once Debian's image ships
it, the script prints `NO BUG` there, which is the fix working. To see the
bug after that, create the VM from `debian-13-trixie-v20261215`, an image
from before the fix (kernel 6.12.121, bug shown on 17 December 2026): use
`--image=debian-13-trixie-v20261215` in place of `--image-family=debian-13`.

You need the `gcloud` CLI logged in to a project where you may create VMs.
This creates one VM with a public address on the project's default network.
You pay for the VM while it exists; the last block deletes it.

**Create a VM** with a gVNIC:

```sh
gcloud compute instances create gve-repro --machine-type=c3-standard-4 \
    --image-family=debian-13 --image-project=debian-cloud --zone=us-central1-a
# or
gcloud compute instances create gve-repro --machine-type=n2-standard-4 \
    --image-family=debian-13 --image-project=debian-cloud --zone=us-central1-a \
    --network-interface=nic-type=GVNIC

gcloud compute ssh gve-repro --zone=us-central1-a
```

| Value | Why |
|---|---|
| `c3-standard-4` | C3 VMs get a gVNIC without asking. In the tests here they came up in the DQO-RDA queue format (one of the ways gve exchanges packet buffers with the host), which has the bug up to 6.12 |
| `n2-standard-4` with `nic-type=GVNIC` | N2 came up as GQI-QPL in the tests here, which has the bug on every kernel without the fix. N2 gets a virtio NIC unless gVNIC is asked for |
| `debian-13` | Ships a 6.12 kernel, so both machine types show the bug without building anything |
| `debian-13-trixie-v20261215` | Optional. The Debian 13 image of 15 December 2026, kernel 6.12.121, the last one before the fix. `--image-family=debian-13` picks Google's newest image, which stops showing the bug once it carries the fix; this name does not change |
| `gve-repro`, `us-central1-a` | Free choices. The delete command below uses the same two |

**Before you run it.** Use a throwaway VM. The script calls `sudo` for
`ethtool`, `dmesg` and the kernel log, resizes the RX ring and puts it back
(the network drops for about a second), and downloads one Debian package
index 100 times through a proxy on `127.0.0.1`. On a kernel with the bug the
kernel logs warnings, and on GQI the driver may reset the NIC, so your SSH
session can stall for a moment. [What it does](#what-the-script-does) and
[what needs root](#what-needs-root-and-why) are listed below.

**Run it** on the VM:

```sh
sudo apt-get install -y git
git clone https://github.com/AmaanC/kernel-bias && cd kernel-bias
URL=http://deb.debian.org/debian/dists/bookworm/main/binary-amd64/Packages.xz PORT=8808 ./reproduce.sh
```

| Value | Why |
|---|---|
| `URL=` | The file to download. It must be served from outside the VM, so the bytes arrive through gve; traffic to the VM's own addresses goes over loopback and never reaches the driver. This one is a Debian package index |
| `PORT=8808` | The local port the proxy listens on. Any free port works |
| `RUNS=` (optional) | How many downloads; 100 by default |

A few minutes later the run ends with one of:

| Last line | Exit | Meaning |
|---|---|---|
| `BUG PRESENT` | 1 | `splice()` failed with `EIO`, or `tee()` with `EFAULT` |
| `NO BUG` | 0 | Every download completed |
| `INCONCLUSIVE: reason` | 2 | Not a gve VM, a queue format that can't show it, a missing tool, or downloads that failed some other way |

On an affected VM:

```
complete downloads:  22 of 100
EIO from splice():   78
kernel warnings since the ring resize (sudo dmesg):
  [77628.123180] WARNING: CPU: 7 PID: 307113 at net/core/skbuff.c:7324 skb_splice_from_iter+0x118/0x300
  [77628.250190] RDX: 0000000080000000 RSI: ffff8f35a754f200 RDI: ffffcf6300debbd0
BUG PRESENT: splice() failed with EIO 78 times, tee() with EFAULT 0 times.
```

This run is the first row of [Tested on](#tested-on): kernel 6.12.113 on an
n2-standard-8 VM, GQI-QPL. 78 of the 100 downloads were cut short. The count
varies from run to run and by queue format.


`RDX` is the page's refcount at the check: `0x80000000` is `INT_MAX + 1`,
the count after it wrapped.

**To see `tee()` fail too**, have the proxy `tee()` each chunk into a spare
pipe. On kernels before 6.5, where `splice()` into a socket doesn't check
the page, the script does this by itself:

```sh
RELAY="relay.py --tee" URL=http://deb.debian.org/debian/dists/bookworm/main/binary-amd64/Packages.xz PORT=8808 ./reproduce.sh
```

```
EIO from splice():   98
EFAULT from tee():   267
kernel warnings since the ring resize (sudo dmesg):
  [257711.144551] WARNING: CPU: 7 PID: 3008617 at include/linux/mm.h:1456 generic_pipe_buf_get+0x51/0x60
  [257711.484572] WARNING: CPU: 3 PID: 3008617 at net/core/skbuff.c:7324 skb_splice_from_iter+0x118/0x300
  [257711.639589] RDX: 0000000080000000 RSI: ff34c0ba1ec28600 RDI: ff89153141c13be0
BUG PRESENT: splice() failed with EIO 98 times, tee() with EFAULT 267 times.
```


**If it doesn't show:**

- `INCONCLUSIVE: ens4 uses virtio_net, not gve`: the VM has a virtio NIC,
  which can't be changed afterwards. Delete it and create one with
  `--network-interface=nic-type=GVNIC`.
- `INCONCLUSIVE: DQO-RDA on ... uses page_pool`: kernels 6.13 and newer
  aren't affected on C3. Use N2, or a 6.12 image.
- `NO BUG` on a VM that should be affected: the bug needs fresh pages. The
  script resizes the ring for that; where `ethtool -G` isn't supported,
  reload the driver and run again at once:

  ```sh
  sudo systemd-run --quiet --wait --collect --unit=gve-reload sh -c 'modprobe -r gve; modprobe gve'
  URL=http://deb.debian.org/debian/dists/bookworm/main/binary-amd64/Packages.xz PORT=8808 ./reproduce.sh
  ```

**Delete the VM** when done. Type `exit` to leave it first; this runs on
your own machine:

```sh
gcloud compute instances delete gve-repro --zone=us-central1-a --quiet
```

### What the script does

1. **Check.** Confirms the interface is driven by gve and reads the queue
   format from the kernel log. Stops with `INCONCLUSIVE` where the bug can't
   show (DQO-RDA on 6.13 or newer).
2. **Fresh pages.** Halves the RX ring and restores it, so gve allocates new
   RX pages. The bug needs them: a fresh page's refcount is exactly
   `INT_MAX`. It also re-arms the kernel's once-per-boot warnings, so the
   run gets its own.
3. **Proxy.** Starts [`relay.py`](relay.py), a TCP proxy that relays the way
   Go's `(*net.TCPConn).ReadFrom` does on Linux: `splice()` from the socket
   into a pipe, then from the pipe into the other socket.
4. **Downloads.** Fetches the file once directly for its size, then `RUNS`
   times through the proxy, and counts complete downloads.
5. **Result.** Counts the `EIO` and `EFAULT` errors the proxy logged and
   prints the kernel warnings since step 2.

`relay.py --copy` relays with `recv()` and `send()` instead, as a control:
no page references are taken, so the bug cannot show.

### What needs root, and why

The script is started as a normal user and calls `sudo` itself. Besides the
result on the terminal it writes one temporary file, the proxy's log, and
removes it on exit.

| Command | Why it needs root |
|---|---|
| `ethtool -G IFACE rx N` | Resizing the RX ring needs `CAP_NET_ADMIN` |
| `journalctl -k`, `dmesg` | Reading the kernel log, for the queue format and the warnings, is restricted on Debian |
| `tee /dev/kmsg` | Writes one marker line to the kernel log, so only this run's warnings are printed |
| `echo 1 > /sys/kernel/debug/clear_warn_once` | Re-arms warnings the kernel prints once per boot; skipped where debugfs isn't mounted |

## 2. Upstream status

Fixed upstream, and in every stable series that took it. As of 2026-12-16:

| | 1/2 "gve: refuse XDP on queue formats without XDP support" | 2/2 "gve: fix RX page refcount overflow from INT_MAX pagecnt_bias" |
|---|---|---|
| CVE, published 2026-12-07 | [CVE-2026-143593](https://www.cve.org/CVERecord?id=CVE-2026-143593) | [CVE-2026-143594](https://www.cve.org/CVERecord?id=CVE-2026-143594) |
| First affected release, per the CVE record | 6.17 | 5.14 |
| Mainline, 7.4-rc4 | [`92c569c28b63`](https://git.kernel.org/torvalds/linux/c/92c569c28b63) | [`3946899dbeac`](https://git.kernel.org/torvalds/linux/c/3946899dbeac) |
| 7.3.y, in [7.3.8](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tag/?h=v7.3.8) (2026-12-06) | [`1adbc20273a6`](https://git.kernel.org/stable/c/1adbc20273a6462ef4eee4e8a5f093d01519324d) | [`4a10fd3d87fb`](https://git.kernel.org/stable/c/4a10fd3d87fb7da767a761bd6031166cac6f97ce) |
| 6.18.y, in [6.18.67](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tag/?h=v6.18.67) (2026-12-06) | [`e021bd12907d`](https://git.kernel.org/stable/c/e021bd12907d6893891a1a757f06de40f5331b2a) | [`e980700076e8`](https://git.kernel.org/stable/c/e980700076e8cbc49860dceb7a3522215b9b27c3) |
| 6.12.y, in [6.12.122](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tag/?h=v6.12.122) (2026-12-14) | not needed: no XDP on DQO | [`7f01d30bb664`](https://git.kernel.org/stable/c/7f01d30bb6642cc66bf5663864f0cdeffb807208) |
| 6.6.y, in [6.6.165](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tag/?h=v6.6.165) (2026-12-14) | not needed: no XDP on DQO | [`6ed99ad576d5`](https://git.kernel.org/stable/c/6ed99ad576d502059fd1b6f4b420917070efd99b) |
| 6.1.y, in [6.1.195](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tag/?h=v6.1.195) (2026-12-14) | not needed: no XDP on DQO | [`befe1818eb7c`](https://git.kernel.org/stable/c/befe1818eb7c5060cee18c0fa201b87d42736f27) |


Neither CVE has a severity score yet. Distributions track them on their
own schedules, for example
[Debian's tracker for CVE-2026-143594](https://security-tracker.debian.org/tracker/CVE-2026-143594).
The kernel documents how it assigns CVEs in
[Documentation/process/cve.rst](https://docs.kernel.org/process/cve.html).

The series was applied to netdev/net by Jakub Kicinski on 2026-11-17 and
reached mainline in 7.4-rc4. Greg Kroah-Hartman took both patches for 7.3.y
and 6.18.y as they were. 2/2 needed a manual backport for 6.12.y, 6.6.y and
6.1.y; those are the patches in [`patches/stable/`](patches/stable/), each
with a `[ Amaan: ... ]` note that says how it differs from mainline, and
each builds with `W=1` and no warnings on its tree. All three were released
on 2026-12-14. 5.15.y and 5.10.y are end of life.

**Six versions on netdev**, the kernel networking mailing list:

| Version | Sent | What changed | Thread |
|---|---|---|---|
| v6 (applied) | 2026-11-12 | 1/2's message says the check also covers GQI-RDA and why. No code change against v5 | [cover letter](https://lore.kernel.org/netdev/20261112091451.22969-1-amaan.cheval@gmail.com/) · [1/2](https://lore.kernel.org/netdev/20261112091451.22969-2-amaan.cheval@gmail.com/) · [2/2](https://lore.kernel.org/netdev/20261112091451.22969-3-amaan.cheval@gmail.com/) · [patchwork](https://patchwork.kernel.org/series/1209348/) · branch [`archive/v6`](https://github.com/amaanc/kernel-bias/tree/archive/v6) |
| v5 | 2026-11-09 | 1/2 keys on the XDP features the driver advertises instead of the queue format, after Joshua Washington's review | [cover letter](https://lore.kernel.org/netdev/20261109100437.331423-1-amaan.cheval@gmail.com/) · [patchwork](https://patchwork.kernel.org/series/1205920/) · branch [`archive/v5`](https://github.com/amaanc/kernel-bias/tree/archive/v5) |
| v4 | 2026-11-06 | First as a two-patch series: 1/2 blocks XDP on DQO-QPL. `USHRT_MAX` used directly, after Maciej Fijalkowski's review | [cover letter](https://lore.kernel.org/netdev/20261106114551.212675-1-amaan.cheval@gmail.com/) · [patchwork](https://patchwork.kernel.org/series/1204124/) · branch [`archive/v4`](https://github.com/amaanc/kernel-bias/tree/archive/v4) |
| v3 | 2026-11-03 | Refill at bias 0 again. Reviewed and tested by Harshitha Ramamurthy | [lore](https://lore.kernel.org/netdev/20261103090651.35399-1-amaan.cheval@gmail.com/) · [patchwork](https://patchwork.kernel.org/project/netdevbpf/patch/20261103090651.35399-1-amaan.cheval@gmail.com/) · branch [`archive/v3`](https://github.com/amaanc/kernel-bias/tree/archive/v3) |
| v2 | 2026-11-02 | Refilled at bias 1, for an XDP case DQO-QPL turned out not to support | [lore](https://lore.kernel.org/netdev/20261102112613.18334-1-amaan.cheval@gmail.com/) · [patchwork](https://patchwork.kernel.org/project/netdevbpf/patch/20261102112613.18334-1-amaan.cheval@gmail.com/) |
| v1 | 2026-10-31 | | [lore](https://lore.kernel.org/netdev/20261031173449.2439047-1-amaan.cheval@gmail.com/) · [patchwork](https://patchwork.kernel.org/project/netdevbpf/patch/20261031173449.2439047-1-amaan.cheval@gmail.com/) |

The `archive/*` branches are frozen at those submissions, so `relay.py` and
`reproduce.sh` stay where a future bisect can find them even if `main` moves
on.

For kernel developers:

| | |
|---|---|
| Series | `[PATCH net v6 0/2] gve: fix RX page refcount overflow with the pagecnt bias`; 6 files changed, 18 insertions, 16 deletions |
| Base | netdev/net [`21f57ec673a1`](https://git.kernel.org/pub/scm/linux/kernel/git/netdev/net.git/commit/?id=21f57ec673a1917547c808cfa81890485fffa03b) |
| Fixes | 1/2: `d8a8ca14c937` ("gve: add XDP_TX and XDP_REDIRECT support for DQ RDA"). 2/2: `9b8dd5e5ea48` ("gve: DQO: Add RX path"), `58401b2a46e7` ("gve: Add rx buffer pagecnt bias"), `82fd151d38d9` ("gve: Reduce alloc and copy costs in the GQ rx path"). Both carry `Cc: stable` |
| Stable | Trees before 6.17 still refuse XDP on DQO-QPL, so there 2/2 stands alone. The backports to 6.12.y, 6.6.y and 6.1.y make the same change at the sites those trees have |
| Check the files | `sha256sum -c patches/SHA256SUMS` |

## 3. The bug and the fix, in short

**The bug.** gve sets every RX page's refcount to `INT_MAX` up front and
hands references to the stack by decrementing its own `pagecnt_bias`, so
passing a buffer up costs no atomic operation. That leaves no headroom: a
fresh page's buffer sits in an skb at exactly `INT_MAX`, and the first
`get_page()` from the stack wraps the count negative. `splice()` of received
TCP data into a pipe takes exactly that reference.

| What a program does | What happens |
|---|---|
| `splice()` from the pipe into a TCP socket | Fails with `EIO` on 6.5 and newer, where the socket checks the page. Proxies that relay with `splice(2)`, such as Go's `io.Copy` and HAProxy's splice options, cut connections short |
| `tee()` of the pipe | Fails with `EFAULT` on any kernel with the bias |
| Holds a fresh RX page on GQI, for example spliced data in a pipe nobody drains | gve's own reuse check sees `page_count() < pagecnt_bias`, warns, and resets the device, dropping every connection on the NIC |

**Why it is intermittent.** A page that has been in use for a while usually
has room, because each reference the stack returns leaves room for one
extra. Fresh pages have none, so the bug shows after boot, after a ring
resize, and whenever the driver allocates new pages.

**Which VMs.** gve has four queue formats, and the host picks one per VM.

| Queue format | Affected kernels | Seen here on |
|---|---|---|
| GQI-QPL, GQI-RDA | Every kernel with the bias and without the fix | N2 (GQI-QPL) |
| DQO-QPL | Every kernel with the bias and without the fix | Not run here |
| DQO-RDA | Up to 6.12. From 6.13 it uses page_pool and is not affected | C3, C3D |

**The fix.** 2/2 uses a bias of `USHRT_MAX` in a `u16`, as igb, igc, ixgbe,
i40e and hns3 do, so the type bounds it and the count keeps ample headroom.
When the bias runs out, it adds a fixed batch of references instead of
topping the count back up to `INT_MAX`, so the refill can't go negative or
race.

Handing out the last reference once every 65,535 buffers instead of once
every two billion is only safe while every consumer keeps its reference
until the driver has recycled the buffer. An `XDP_REDIRECT` from DQO-QPL to
an AF_XDP socket in copy mode doesn't, and DQO-QPL never advertised XDP. So
1/2 refuses XDP on any queue format the driver advertises no XDP features
for, today DQO-QPL and GQI-RDA (where `XDP_TX` would also write into a TX
FIFO that raw addressing never allocates).

**In plain words.** [docs/call-graph.md](docs/call-graph.md#the-short-version)
tells the same story as a box with a counter on its lid and a batch of
tickets bought in advance, then follows one page through the code.

## 4. What's here

```
.
├── README.md
├── reproduce.sh                    the reproducer: start here
├── relay.py                        its proxy: relays with splice(2); --tee and --copy for the variants
├── patches/                        the series as mailed to netdev (v6, the version applied)
│   ├── 0000-cover-letter.patch
│   ├── 0001-gve-refuse-XDP-on-queue-formats-without-XDP-support.patch
│   ├── 0002-gve-fix-RX-page-refcount-overflow-from-INT_MAX-pagecnt_bias.patch
│   ├── SHA256SUMS
│   └── stable/                     2/2 backported by hand, as replies to the FAILED mails; all three are released
│       ├── 6.12.y-0001-gve-fix-RX-page-refcount-overflow-from-INT_MAX-pagecnt_bias.patch
│       ├── 6.6.y-0001-gve-fix-RX-page-refcount-overflow-from-INT_MAX-pagecnt_bias.patch
│       └── 6.1.y-0001-gve-fix-RX-page-refcount-overflow-from-INT_MAX-pagecnt_bias.patch
├── docs/
│   ├── call-graph.md               one RX page from allocation to EIO, EFAULT and the reset, in code; why the fix is correct; the kprobes that measured it
│   └── call-graph-igb.md           the same path through igb, which uses the same trick safely, and why
└── LICENSE
```

## 5. Details

### Tested on

| Kernel | VM | Format | Stock | Fixed |
|---|---|---|---|---|
| 6.12.113 (Debian 13) | n2-standard-8 | GQI-QPL | `EIO` ×78 in 100 | 100 of 100 |
| 6.12.113 (Debian 13) | c3-standard-4 | DQO-RDA | `EIO` ×36 in 100 | 100 of 100 |
| 6.12.113 (Debian 13) | c3d-standard-4, AMD SEV | DQO-RDA | `EIO` ×42 in 100 | 100 of 100 |
| v7.3 mainline | n2-standard-8 | GQI-QPL | `EIO` ×77 in 100 | 100 of 100 |
| 7.0 (Ubuntu 24.04) | c3-standard-4, Intel TDX | DQO-RDA | not affected | not affected |


DQO-RDA moved to page_pool in 6.13, so on 7.x only GQI and DQO-QPL are
affected. "Stock" is the unmodified kernel and "Fixed" is the same kernel
with the fix; both columns count results over 100 downloads.

- The fix also passed with the bias forced to 1, with `--tee`, and behind Go
  and HAProxy proxies.
- It builds `allmodconfig W=1` clean.
- Re-tested on c3-standard-8 (DQO-RDA, 6.12.113): no `EIO`, `EFAULT` or
  reset.
- 2/2 has been v3's diff with `USHRT_MAX` used directly since v4. Harshitha
  Ramamurthy (Google) reviewed and tested it, and Maciej Fijalkowski (Intel)
  reviewed it.

## 6. Thanks

The fix is better for the people who read it:

- **Harshitha Ramamurthy** (Google) reviewed 2/2 and tested it.
- **Joshua Washington** (Google) reviewed 1/2 and suggested keying the check
  on the XDP features the driver advertises instead of on the queue format.
- **Maciej Fijalkowski** (Intel) reviewed 2/2 and asked for `USHRT_MAX` to
  be used directly.
- **Sashiko**, netdev's review bot, pointed at the XDP case on DQO-QPL that
  became 1/2, and at what the check means for GQI-RDA.
- **Jakub Kicinski** applied the series to netdev/net, and **Greg
  Kroah-Hartman** carried it to the stable kernels.

## License

GPL-2.0, as the driver. See [LICENSE](LICENSE).
