# os-topdevices

OPNsense dashboard widgets: top local devices by traffic, from the built-in
NetFlow/Insight aggregator, and since 0.5.0 the devices connected now (see
*Connected devices*). No extra collector required.

Screenshots, a tour and common questions:
[Top Devices for OPNsense](https://windows-hq.com/opnsense-topdevices/) on Windows-HQ.

## Features

- **Live** — each device's current download and upload, updated every second,
  from the firewall's connection table (see *Live traffic*)
- **Date range** — last hour, 24 hours, today, yesterday, 7 days, or a custom
  from/to range. One starting within the last 50 hours, Yesterday included, is exact
  to the second, read from NetFlow's raw flow log, which the plugin keeps for two days
  (see *Keeping the flow log*); older ones snap to the buckets NetFlow keeps. The
  caption shows the exact span (see *Upstream API limitations*)
- **Download / upload split** per device, plus the combined total
- **All traffic or internet only** — the latter counts flows at the WAN,
  so purely local traffic is excluded
- **VPN clients counted from the tunnel** (0.4.0): their real traffic, internet included, in every range within 50 hours
- **Filter** by network (LAN / IOT / GUEST / …), or free-text on hostname or IP
- **Sort** on any column, ascending or descending (NetFlow ranges; Live keeps its
  own order)
- **Row count** selectable at 10 / 20 / 50 / 100
- **Detail column** beside the table, so the list stays visible while you click
  through devices; collapses to below the table when the widget is narrow
- **Drill-down** — click a device for its top peers, top ports and direction split
- **Charts** — pie of totals, or a stacked bar of download vs upload; in Live,
  also a line graph of each device's download over the last minute
- **Selections persist** across refreshes and reloads (localStorage)
- **Refresh control** in the widget header, and a loading overlay while the
  export is being fetched
- The widget **resizes to its content** after filtering, via gridstack's
  `resizeToContent`, and can be made as tall as all its rows (see *Height*)
- **Configurable** — rows to show, default range, default chart, refresh interval
- **Connected devices** (0.5.0) — a second widget: the devices on each network now and
  since when, and those seen in the last 7 days (see *Connected devices*)

The active window is shown in OPNsense's own date format, to the second and with
the timezone, e.g. `Tue Sep 22 12:11:42 VST 2026`. Midnights, the custom range
fields and every caption follow the time zone set under **System → Settings →
General**, whatever the browser's own; the browser's is used only when the firewall
does not say (before 0.3.0 it always was), and since 0.3.2 the caption then says so,
and later refreshes ask the firewall again - unless it named a zone this browser does
not know, which the caption then names. A day reads `00:00:00 → 23:59:59`.

The widget keeps its own refresh timer (since 0.3.2; the dashboard's own keeps the
interval the page was opened with): a changed refresh interval applies at once, and
an open Today or Yesterday moves on to the new day 5 seconds after midnight, whatever
the interval, by whichever of the browser's and the firewall's clocks reaches it last
(each answer tells the widget how far ahead the browser's clock runs: up to an hour
for Yesterday; a browser more than five minutes fast cannot read Today, Last hour or
Last 24 hours from the flow log at all, and Today then moves on at its own midnight).
In a day's very first second, Today says it has only just begun.

**Height.** The table has no height of its own (since 0.3.3; before, in a widget
wider than 780 px, it stopped at 420 px): the widget is as tall as the rows it shows,
and you choose how much of that to see. Under **Edit Dashboard**, drag its bottom
edge, then **Save**. A widget shorter than its rows scrolls as a whole, with the
table header staying on top, and a newly added one opens at up to 1,000 px. The
dashboard keeps the height you save as the widget's *maximum* on every load, so a
height saved while the widget was showing fewer rows stays in force until you drag
it taller and save again. Beside the table, a device's panel starts level with the
first row, just under the header, whichever row you click (0.3.3 to 0.4.0 opened it
level with the row clicked). Sorting, filtering and Live's re-sorting leave it there,
and in a widget that scrolls it stays just under the header.

Nothing is hardcoded. Local networks are derived from the firewall's own
interface configuration (anything outside RFC1918 is treated as upstream, so a
public WAN subnet is never mistaken for local devices). Hostnames are merged from DHCP leases and
static dnsmasq host records, with the static record winning where both exist -
static hosts (servers, cameras, the firewall) never appear in the lease table
at all. Every limit and default is a widget option.

## What the numbers mean

The **All traffic / Internet only** selector decides this.

*All traffic* counts everything — internal plus internet — so an NVR pulling
camera streams would dominate the list with bytes that never reach the WAN.

*Internet only* counts a flow just once, on the upstream interface, so purely local
traffic disappears entirely. The upstream device is derived from the interface
configuration, never hardcoded: for Live and for ranges starting within the last
50 hours, every interface with a default route or a public address; for older ranges,
the one addressed outside RFC1918, excluding loopback and link-local. The difference
can be dramatic: a device whose traffic is almost all local can show gigabytes of
total traffic and only megabytes of internet.

The active scope is always printed beside the date range, so a figure is never
ambiguous about which it is.

The widget's byte counts are decimal - 1 GB is 1,000,000,000 bytes - as core's own
dashboard widget code (`BaseWidget._formatBytes`) and an ISP's meter count them.
Before 0.3.2 it divided by 1024 and still wrote GB, so a figure in GB read about 7%
lower (5% in MB, 9% in TB). Some of core's own figures still divide by 1024, and read
that much lower for the same bytes: **Reporting → Insight**'s Details table, the
Bytes row of the In/Out/Total table under its Top usage pies, and the Interface
Statistics widget's tooltip (its table is decimal). Insight's Top usage pies and its
Interface totals graphs (in bits/sec) count in 1000s, as the widget does. The
storage sizes in this README, such as the kept log's 1 GB cap, are binary.

Totals are keyed on `dst_addr`. NetFlow records each flow once per interface it
crosses, with source and destination swapped between the two observations, so
matching "device is source *or* destination" double-counts every byte and makes
the in/out split meaningless. Keying on destination counts each flow once and
makes the drill-down reconcile with the table row (verified to within 0.1%).

## Peer names in the drill-down

Peer addresses are resolved via reverse DNS (`diagnostics/dns/reverse_lookup`),
cached per address. Be realistic about what this gives you: it names the *hosting
provider*, not the site. Apple and Instagram addresses resolve usefully; AWS,
Google Cloud and Akamai resolve to generic infrastructure names; Cloudflare
publishes no PTR at all. On a typical sample 5 of 8 peers resolved, but only one
identified an actual service.

NetFlow records addresses, ports and byte counts - there is no hostname, no TLS
SNI and no HTTP path in the data, so true per-flow domains are not obtainable
from this source however it is queried. A DNS filter such as Pi-hole knows which
domains a client asked for, but its query log records only the reply *type*, not the answer
address, so domain-to-IP correlation is not possible either. Real per-flow
domains require deep packet inspection (Zenarmor, Suricata), which is a
different tool entirely.

## WireGuard clients: counted from the tunnel

NetFlow never sees a WireGuard client's internet traffic. Capture attaches to an
interface's Ethernet node and a `wg` interface has none, so a ticked tunnel interface
gets no collector (the NetFlow status's collector count is two per interface that
works). What NetFlow does record is the client's traffic with *local* devices, on the
LAN or VLAN side. Its internet traffic leaves the WAN after NAT, carrying the
firewall's address.

Since 0.4.0 the plugin counts VPN clients from the kernel's per-peer tunnel counters
instead, the ones the WireGuard widget shows: every minute
`/usr/local/opnsense/scripts/topdevices/tunnels.py` (a second line in the plugin's
cron file) appends each peer's received and sent bytes to `/var/log/topdevices/tunnels.<UTC day>`,
and `flows.py` differences consecutive samples into per-minute traffic.

- **All traffic** for a VPN client is its tunnel figure. It counts the encrypted
  packets, so it includes WireGuard's own overhead (handshakes, keepalives, headers):
  a few percent on bulk traffic.
- **Internet only** is the tunnel figure less the local traffic NetFlow saw over the
  same minutes (from the first sample on), never below zero: an estimate, a few percent high for the same reason.
- **Down** is what the firewall sent to the client, as the widget's columns read for
  every device. The WireGuard widget's arrows are the firewall's: its ↑ is this Down.
- Such rows carry a small **tunnel** tag; the caption says "VPN figures cover from …"
  when the samples start later than the range. The client's panel adds a line with its
  internet figure, counted from the tunnel, in both scopes (the row shows the figure
  of the scope you picked); its peers and ports stay the local ones NetFlow recorded
  (internet peers are not in the counters).
- **From install time.** The samples begin when 0.4.0 is installed and are kept 51
  hours, like the flow log. Ranges served from NetFlow's records (Last 7 days, custom
  ranges older than 50 hours) still show VPN clients local-only.
- **A peer's device address** is the first IPv4 `/32` among its allowed IPs. A peer
  with none (a whole subnet) is not counted; one with several is credited to the first
  and the others named in the system log. A peer that also carries a whole subnet (a
  site behind it) is credited with that subnet's traffic under its `/32`, and named
  in the system log too.
- Without WireGuard, or without peers, the sampler writes nothing and nothing changes.

The **Live** view attributes VPN internet traffic by itself: the pf state table keeps
each connection's address from before NAT.

## Live traffic

Pick **Live** in the range list for each device's current download and upload,
in bits per second, updated every second (or every 2 or 5 seconds, a widget
option). NetFlow is not involved: a small sampler on the firewall
(`/usr/local/opnsense/scripts/topdevices/live.py`) reads the pf state table once
per interval and streams per-device rates to the widget through configd, the
way core's own Traffic Graph streams interface counters.

- **Accuracy.** Checked against the kernel's WAN counters, less 14 bytes of
  Ethernet header per frame, on the reference install: over 380 sliding 60-second
  windows above 1 Mb/s, attributed traffic came to 98.7-102.7% of WAN download and
  98.5-101.8% of upload, and a cross-check against a VLAN's own counters
  agreed to 97.0-99.2%. Core's iftop-based *Top talkers* read 32-68% of the same
  steady load, which is why it is not used.
- **What the numbers are.** Rows and the pie and bar charts show a 3-second
  average, refreshed each interval; the line graph plots each interval's own rate,
  and the WAN figure beside the range is the last interval alone.
- **Which devices.** With nothing picked, the table always shows exactly the row
  count you chose. It starts busiest first, and after that only the busiest device
  moves: to the top, entering if it was not listed, while the bottom row drops
  off. The rest are topped up with recently seen devices, then other known ones,
  at 0 b/s, and nothing moves while the pointer is over the table. A device you
  have selected stays listed until you deselect it. To watch
  particular devices, tick them in the *Devices* picker beside the network filter:
  it lists every known device (DHCP leases, host records and anything Live has
  seen), with a search box and select all / none. The table then shows exactly
  those devices, idle ones at 0 b/s, A to Z. Picks are remembered in the browser.
  The network filter and search still apply.
- **Charts.** Live adds a **Line** graph, its default: each listed device's
  download over the last 60 seconds, scrolling like core's Traffic Graph, with
  upload in the tooltip. Live remembers its own chart choice; the NetFlow ranges
  keep theirs. The line and bar charts' y-axis only grows - its top holds the
  highest value seen, rounded up - and starts fresh when you enter Live, change
  scope, network, search or picks, or press refresh.
- **No column sorting in Live.** A header click changes nothing there; the NetFlow
  ranges sort as before. The figures update in place, so a click on a row always
  lands.
- **What it cannot see.** A connection that opens and closes between two samples;
  traffic between two devices on the same network, which never reaches the
  firewall; and IPv6, which is counted but not attributed - the summary line says
  how many connections that is.
- **Behind an ISP router.** The WAN is found by its default route as well as by
  its address, so a WAN with a private address (double NAT) works. Since 0.2.0
  so do NetFlow ranges starting within the last day, and since 0.3.0 within the last
  50 hours; older ranges still use the address-only rule.
- **Cost.** One sampler per open dashboard, only while Live is on screen and the
  tab is visible. It measures its own CPU and slows down rather than use more
  than 10% of one core, and says so (*throttled to N s*). It restarts itself every
  hour; the browser reconnects about a second later.
- **Self-check.** Each update compares the attributed traffic with the WAN
  counters over the last 60 seconds. If they disagree by more than 10% - the sign
  of a firmware update having changed pfctl's output - the widget says so instead
  of showing quietly wrong numbers.
- **Access.** The stream and the recent ranges need the *Dashboard: Top Devices*
  privilege. It shows every device's peers, as Diagnostics → States does. OPNsense
  offers a widget only to users who hold the privileges of every endpoint it
  declares, so from 0.1.0 a non-root user needs this privilege to see the widget
  at all. The recent ranges also need *Diagnostics: Network Insight*, so they
  never show more than core's own NetFlow pages would.

## Connected devices

Since 0.5.0 a second widget, **Connected devices**, shows who is on the network right
now and since when, and when each device that left this week was last seen. Add it
from the widget picker like Top Devices, which it leaves unchanged.

- **What it shows.** A line counting both lists ("12 connected · 3 seen this week"),
  then one table, *Host name*, *IP address*, *MAC address* and *Status*, grouped by
  internal network in the order the interfaces are assigned (LAN, then OPT1, OPT2 and
  so on), each group's header with its count ("LAN · 12 connected"), then a **VPN**
  group for WireGuard clients. A click on a group's header, or Enter or Space on it,
  closes and opens that group; the groups start open, and each browser remembers the
  ones you closed. Within a group, named devices come first in natural
  order (9 before 10), then the unnamed ones by address. A connected device's status
  is a filled green dot with how long ago this visit began (*2 h 14 min*); its
  tooltip gives the time it connected, the vendor and when Host discovery first saw
  it. One already connected when tracking began shows the dot alone, its tooltip
  saying *Connected since before* that time (with the date).
- **Not connected · seen in the last 7 days.** A section under the groups, newest
  first, its rows greyed with a hollow dot: *Last seen 25 min ago* when seen earlier
  the same day, else *Last seen Sat 09:29*. It starts closed; a click on its header,
  or Enter or Space on it, opens and closes it, and each browser remembers how you
  left it. A device unseen for longer than 7 days drops off the widget; it stays under
  Interfaces → Neighbors. The state never rests on colour alone: the dots differ in
  shape, screen readers hear "Connected", and the rows not connected say *Last seen*.
- **Refresh.** Every 60 seconds, and at once from the refresh button before the link
  icon, which opens core's host discovery page; a click while a read is under way
  starts no second one. Clock times, and "the same day", follow the firewall's time
  zone, as in Top Devices.
- **Connected** means heard from within the last 20 minutes: in the ARP table now (the
  firewall keeps an entry that long), or seen by Host discovery through any of the
  device's addresses, IPv4 or IPv6. A device is its MAC address. Only internal
  networks count: enabled interfaces with a static IPv4 address and no upstream
  gateway in their settings, as core's NAT reflection decides. The firewall's own
  addresses, and the ARP table's permanent and expired entries, are never listed. A
  WireGuard peer is connected when its latest handshake is at most 5 minutes old,
  core's own "online" rule; one that never completed a handshake is never listed.
- **Visits.** A cron job runs `connected.py track` every minute and records when each
  connected device's current visit began, in `/var/db/topdevices/connected.json`
  (root only, written atomically). A visit goes on while the device is heard from again
  within 30 minutes; a longer gap ends it, and the next sighting starts a new one. A
  device that moves to another network keeps its visit. The devices already there at
  the first run date their visit "before" that run's time, as do those there when
  tracking starts afresh after a pause longer than the gap, or after the clock went
  back; they show the dot alone. So does a device that arrived since the last run,
  until the next one, and every device once tracking has not run for over 3 minutes,
  with a note saying so. Its errors go to the system log.
- **Seen in the last 7 days** is Host discovery's newest sighting of a device not
  connected now, within 7 days, or, for a VPN client, its latest handshake.
- **Names and addresses.** The address is the device's unexpired Dnsmasq lease on an
  internal network (the longest-lasting one), else its newest IPv4 sighting there, and
  that address's network is its group. A VPN client's address is the first /32 among
  its allowed IPs. The name is the Dnsmasq reservation holding the MAC, else the one
  holding the address, else the host name the device gave DHCP, else *(unnamed)*; a VPN
  client's is its peer's name. Reservations come first, as in Top Devices, so the two
  widgets agree.
- **Host discovery** (Interfaces → Neighbors → Automatic Discovery, on by default in
  26.7). *On*, it gives the first sightings, and it remembers the devices that left
  for the 7-day list. *Idle* (it answers, but has heard nothing on the internal
  networks for 20 minutes): presence rests on the ARP table, its history is still
  used, and a note says that last-seen times may be earlier than the devices really
  left. *Off*: the devices come from the ARP table alone, without first sightings, and
  the 7-day section lists VPN clients only.
- **When a source can't be read**, the widget shows the rest and a note for each one
  missing: Host discovery (read as off), the ARP table (Host discovery alone), or
  WireGuard (no VPN rows). Without `wg`, or with no tunnels, there is simply no VPN
  group, and without Dnsmasq's lease file no names from leases. Only when both host
  sources fail, or `config.xml` can't be read, does it say *Cannot read the host
  list.*, and it then lists nothing: a stale list is never left standing.
- **Access.** The endpoint, `GET /api/topdevices/connected/list`, is read-only and
  needs the *Dashboard: Connected devices* privilege and core's *Diagnostics: ARP
  Table*, as it shows what the ARP table page shows and more; the dashboard offers
  the widget only to users who hold both. *Dashboard: Top Devices* does not open it,
  nor it the Top Devices widget. No key material is read: WireGuard's public keys,
  handshakes and allowed IPs only, and the keys never reach the browser.

**Known limits.**

- A device that leaves stays connected for up to 20 minutes: the firewall keeps it in
  its ARP table that long. An absence of under 30 minutes, and sometimes one of up to
  50, keeps its visit going.
- A battery device that sleeps between events shows as connected only while awake.
- A device that only talks to others on its own network, such as a server used only
  from the LAN, can show as not connected while it runs: the firewall hears a device
  only when it uses the firewall or announces itself.
- Without Host discovery, the 7-day section lists VPN clients only, and a reboot
  clears those: WireGuard forgets its handshakes.
- Names from Dnsmasq only (with Kea or ISC DHCP, every device but the VPN clients
  reads *(unnamed)*), and IPv4 addresses only.
- A WAN with a static address and no upstream gateway in its settings counts as
  internal, as it does for core's NAT reflection, so its modem is listed.
- The upgrade from 0.4.x needs the bootstrap command once, or two installs (see
  *Install without building*).

## Upstream API limitations

Both were measured against a live firewall, not assumed:

1. **`top` ignores filter arguments, and has no notion of direction.** Eight
   filter syntaxes (path segment, query string, `if=`, `direction=`,
   `dst_addr=`, …) all returned byte-identical results, and the endpoint returns
   one scalar per address, so it cannot produce a download/upload split. Two
   exports can:
   - **`FlowSourceAddrTotals`**: download and upload per address, in 5-minute
     buckets for the last hour, hourly ones for the last 24 hours and daily ones
     for a year. It backs the table and chart for *all traffic*.
   - **`FlowSourceAddrDetails`**: adds the peer, the port and the interface a flow
     crossed, in daily buckets only (kept 62 days; exporting a day takes a few seconds). It backs
     *internet only* and the drill-down.

   Each export is fetched once per window and cached. That is why the default
   refresh interval is deliberately slow — changing filters, sorting or charts
   costs nothing.

2. **Buckets are aligned to UTC, and the export rounds a window's start down to
   a bucket.** A daily bucket starts at 00:00 UTC: 10:00 at UTC+10, 11:00 at UTC+11.
   The firewall's time zone changes only how buckets are printed. Up to 0.1.1 the
   widget read the daily details for every range and showed the window it had
   asked for, so *Last hour* really showed everything since 10:00, *Last 24
   hours* and *Today* both everything since 10:00 the day before, and
   *Yesterday* two days. Since 0.1.2 it reads the finest buckets still kept for
   the window, snapped to the nearest bucket boundaries, and never a bucket core
   may already have dropped:

   | Range | All traffic | Internet only |
   |---|---|---|
   | Last hour | the 5-minute buckets within it (55–60 min) | daily |
   | Last 24 hours | the hourly buckets within it (23–24 h) | daily |
   | Today | from local midnight: 5-minute buckets in its first hour, then hourly | daily |
   | Yesterday | the calendar day: hourly just after midnight (from 01:00), then daily | daily |
   | Last 7 days | daily | daily |
   | Custom | the finest buckets still kept for its start | daily |

   Hourly buckets are UTC hours. In a time zone with a half-hour offset, Today
   starts at the nearest one — 00:30 in India. A day with a clock change is 23
   or 25 hours long, and Yesterday follows it.

   The caption shows the span the figures cover. When daily buckets stand in
   for a shorter range, a note under it says so — for internet only, for
   example, *"Internet only is kept per day (days start at 10:00): these cover
   10:00 → 19:08"*. Core keeps the details for 62 days and the daily totals for
   a year. A range reaching further back is cut to what is kept, and the note
   says so, or says there is no data at all. The drill-down's peers and ports
   come from the daily details. When those cover more than the table's window,
   the panel says so, and its download and upload stay the table's. A range
   reaching back before NetFlow began collecting starts at the oldest bucket that
   came back, with the note *"NetFlow has no records before Sat 19 Sep 10:00"*; one
   with nothing at all says *"No NetFlow data for this range"*.

   Each scope reads its own export. Switching scope reloads at the moment already
   on screen, so both scopes describe the same span, and switching back is served
   from the cache.

3. **Since 0.2.0, recent ranges read the raw flow log instead.** A range that starts
   within the last 50 hours - Last hour, Today, Last 24 hours, Yesterday, or a custom
   one (the last day only, before 0.3.0) - is read by the plugin's `flows.py` from
   `/var/log/flowd.log`, its rotations and the files the plugin keeps (see *Keeping
   the flow log*), which hold every flow with its interfaces. It is exact to the
   second in both scopes, and agrees to the byte with core's own parser and
   aggregators run over the same files. A read takes about a second on up to half the
   firewall's cores, and there is no rate limit: the widget refreshes slowly, and only
   while a dashboard is open. Core keeps that log by size, not time: about 110 MB,
   which is roughly a day on a busy home network and less on a busier one; the plugin
   keeps it for two days. Where the log does not reach back to a range's start, all
   traffic is filled in from core's hourly records within their day (the oldest hour
   counted in proportion), and internet only says how much it covers; a range reaching
   back past both is read from NetFlow's records instead, with no note. The table above
   still applies to older ranges, and to recent ones when the raw log cannot be read
   (the caption says so). NetFlow reports a long connection every 30 minutes
   (`activeTimeout`), so the most recent half hour can under-count a long download.
   One known edge: while core holds rows stamped in the future (after the firewall's
   clock jumped back), its cleanup can drop the oldest hourly record early, and Last
   24 hours can then be short by up to that hour's part of the range, with no note.

## Keeping the flow log

Core rotates `/var/log/flowd.log` at 10 MB and keeps ten rotated files: about a day
on a busy home network. Since 0.3.0 the plugin keeps them for two days, so Yesterday
is exact.

- **How.** Every 10 minutes `/usr/local/etc/cron.d/topdevices` runs
  `/usr/local/opnsense/scripts/topdevices/keep.py`, which hard-links each file core has
  rotated into `/var/log/topdevices/`. A hard link is a second name for the same file:
  core's renames leave it alone and its delete drops only core's name, so nothing is
  copied and nothing of core's is changed. The job is not in the GUI's cron list; the
  installer puts it in place, and the weekly job keeps it there.
- **How long.** A kept file is deleted once it was last written to more than 51 hours ago, and the
  directory never holds more than 1 GB, oldest first, and never the last 512 MB free
  on that filesystem (the root filesystem on a single-partition install, RAM if
  /var/log is a RAM disk). Resetting NetFlow's data (Reporting → Settings) also clears
  the kept log within 10 minutes.
- **What it holds.** Raw flow records, readable by root only, as core's are.
- **The tunnel samples** live beside the kept files (`tunnels.<UTC day>`, root only,
  under 100 KB a day per peer) and are pruned by age after 51 hours (the size caps
  above apply to the kept log only).
- **After install** the kept log starts with what core still holds, so Yesterday is
  exact from the first midnight after install, as long as the install day's first
  records were still in core's log. Until then, and wherever the kept log has a gap
  (the job stopped for most of a day, or the cap was reached), a range reaching back
  past it is read from NetFlow's records, as before.

## Install without building

Run once on the firewall as root:

    fetch -qo /tmp/td.tgz https://codeload.github.com/nycoagung/opnsense-plugin-topdevices/tar.gz/refs/heads/main && \
      rm -rf /tmp/tdx && mkdir -p /tmp/tdx && tar -xzf /tmp/td.tgz -C /tmp/tdx && \
      sh /tmp/tdx/opnsense-plugin-topdevices-main/install.sh

Then hard-refresh the dashboard (Cmd+Shift+R) and add **Top Devices**, and since
0.5.0 **Connected devices**, from the widget picker. Afterwards
`configctl topdevices install` does the same thing.

**Upgrading from 0.0.1:** run the bootstrap command above once. The 0.0.1
installer only knows its own three files, so `configctl topdevices install` (or
the weekly cron job) installs the new widget and installer but not the live
backend; running it a second time completes the upgrade, still without SSH. From
0.1.0 on, non-root users need the *Dashboard: Top Devices* privilege (called
*… live traffic* before 0.2.0), or the widget disappears for them (see
*Access* under *Live traffic*).

**Upgrading from 0.1.x to 0.2.0:** run the bootstrap command above once, too.
The 0.1.x installer only knows its own six files, so one run of
`configctl topdevices install` (or of the weekly job, once `main` carries 0.2.0)
installs the new widget and installer but not `flows.py`, its controller or its
configd actions. Until a second run completes the upgrade, recent ranges fall
back to NetFlow's records, with the widget's note.

**Upgrading from 0.2.0 to 0.3.0:** run the bootstrap command once, too. The 0.2.0
installer only knows its own eight files, so one run of `configctl topdevices install`
(or of the weekly job) installs everything but `keep.py` and its cron file; until a
second run, Yesterday is read from NetFlow's records.

**Upgrading from 0.3.0 to 0.3.1:** nothing to do. The 0.3.0 installer only knows its
own ten files, so the first run of `configctl topdevices install` (or of the weekly
job) installs everything but `uninstall.sh` and its action, and the next run adds
them. Nothing else changes in 0.3.1.

**Upgrading from 0.3.1 to 0.3.2:** nothing to do: the same eleven files, and only the
widget changes (the scripts only carry the new version number). Reload the dashboard
to pick it up.

**Upgrading from 0.3.2 to 0.3.3:** likewise nothing to do. A widget saved at a small
height keeps it until you drag it taller under Edit Dashboard and save (see *Height*).

**Upgrading from 0.3.3 to 0.3.4:** nothing to do: the same eleven files. The two API
controllers declare their types and the scripts carry the new version number; nothing
you can see changes.

**Upgrading from 0.3.1 through 0.3.4 to 0.4.0:** run the bootstrap command once, or
`configctl topdevices install` twice. Those installers only know their eleven
files, so the first run installs those from 0.4.0, the new installer and the new cron
file among them: the cron file's sampler line then fails silently every minute until
the second run adds `tunnels.py`, completing all 12. Hence the bootstrap once, or
`configctl topdevices install` twice straight away. VPN clients stay local-only until
the sampler has run twice.

**Upgrading from 0.4.0 to 0.4.1:** nothing to do: the same twelve files, and only the
widget changes (the scripts only carry the new version number). Reload the dashboard
to pick it up.

**Upgrading from 0.4.0 or 0.4.1 to 0.5.0:** run the bootstrap command once, or
`configctl topdevices install` twice straight away. Those installers only know their
twelve files, so the first run installs those from 0.5.0, the new installer, the
three-line cron file and the new privilege among them, but not `connected.py`, its
controller or the Connected devices widget, and its actions file has no `connected`
action: the tracker's cron line fails silently every minute until the second run
completes all 16. Non-root users need *Dashboard: Connected devices* and *Diagnostics:
ARP Table* to be offered the new widget (see *Access* under *Connected devices*).

Sources come from **codeload**, which serves the git ref directly: one request
for the whole tree, no rate limit, current content. The two alternatives both
fail here — the **GitHub API** costs one rate-limited request per file (60/hour
per IP, and it is the firewall's own public address that counts), and
**raw.githubusercontent** is CDN-cached, lags pushes by minutes and is cached per
edge, so it silently served stale files here more than once.

Files are staged beside their destination and renamed into place, so a failed
fetch cannot half-install, and the script can safely replace itself — `cp` over a
running script shifts the shell's read offset and kills it mid-file, `mv` does
not. Running it from an already-extracted archive installs from there, making the
bootstrap exactly one fetch.

### Self-healing via cron

These files are not owned by any package, so a firmware upgrade can remove them.
The installer therefore also drops a copy of itself in
`/usr/local/opnsense/scripts/topdevices/` and registers a configd action, so the
refresh can then be scheduled from **System → Settings → Cron** by picking
*Install/refresh TopDevices dashboard widget* — no further SSH.

Two things worth being clear about:

- **Cron does not avoid root.** OPNsense runs cron jobs through configd, as root.
  What cron avoids is an interactive SSH session.
- **Cron cannot run arbitrary commands.** It only invokes registered configd
  actions, so the action file has to be installed first - which is itself a root
  filesystem write. The first install needs a shell either way; the payoff is
  that every subsequent refresh does not.

The installer is idempotent and safe to run repeatedly. It rewrites the configd
action file only when its content changes, so the weekly run normally restarts
nothing. When the file does change, configd restarts detached, a second after the
installer finishes: `configctl` and cron run the installer through configd, and a
synchronous restart would cut off configd's reply to them.

## Build as a real package

Requires a FreeBSD host matching the target ABI (26.7 / amd64 / FreeBSD 15.1):

    git clone https://github.com/opnsense/plugins
    cp -R opnsense-plugin-topdevices plugins/net-mgmt/topdevices
    cd plugins/net-mgmt/topdevices && make package

That builds `os-topdevices-<version>.pkg`, the version being the Makefile's
`PLUGIN_VERSION`; `pkg add` it on the firewall, or run
`make upgrade` instead of `make package` to build and install in one step.
GitHub releases carry source only - no prebuilt package is published.

Rebuild whenever the OPNsense ABI changes (major releases).

## What has been verified, and what has not

Verified by measurement against a live firewall, not by reading the code:

- **The download/upload split reconciles to 0.00%** against the `top` leaderboard
  for every device, and the direction is semantically right — devices that mostly
  send read as almost entirely upload, devices that mostly receive as almost
  entirely download.
- **Local-network derivation** finds every interface network and correctly
  rejects the public WAN, loopback and CGNAT `100.64/10` — the last of which a
  naive "is private" check accepts.
- **The drill-down reconciles** with its table row to within 0.1%, once keyed on
  `dst_addr`; matching src-or-dst double-counts every byte and makes the
  direction split come out identically 50/50.
- **The date format** matches the firewall's own `date` output character for
  character, including the timezone abbreviation.
- **Cron self-heal works unattended** — observed pulling a new build and swapping
  the widget on schedule with no manual trigger.
- **VPN clients from the tunnel counters (0.4.0)**: the Today figures track the
  WireGuard widget's own counters (see the 0.4.0 note below).

**Live (0.1.0)**, measured on the reference install (OPNsense 26.7.4)
on 2026-09-23:

- **The parser agrees with core's own** on every state of the live table, with
  none unreadable and no mismatch, and the test suite passes on the firewall's
  Python 3.13.
- **Accuracy**: the 60-second windows and the VLAN cross-check under *Live
  traffic*. A speed test through a VPN tunnel reconciled with the test's own byte
  count plus the tunnel's overhead, and named devices carried 99% of the WAN
  download while it ran.
- **WireGuard clients** appear under their tunnel addresses. A tunnel from the
  LAN no longer upsets the self-check.
- **Cost**: a median 24 ms of CPU per 1-second sample (95th percentile 52 ms) with
  700-1,600 states; the sampler used about 1.6% of one core and never throttled.
- **Lifecycle**: hiding the dashboard tab stops the sampler within about 2 s,
  showing it starts a new stream at once, NetFlow ranges run none, and after
  `service configd restart` the widget reconnects by itself within about 2 s.
- **Upgrade under configd**: `configctl topdevices install` with a changed action
  file rewrote it, restarted configd detached and returned - the weekly job's
  path.
- **Soak**: the sampler restarted after exactly one hour and the stream was back
  2.2 s later; its memory stayed at 18-22 MB, following the size of the state
  table rather than time.
- **The NetFlow ranges** behave as in 0.0.1, checked by hand through every range
  and control. (0.0.1's ranges were wrong; see below.)

Not verified: non-root users, IPv6 attribution (not attempted: no routable IPv6
there), multiple WANs, and a device behind a traffic-shaper pipe.

**NetFlow ranges (0.1.2)**, measured on the reference install on 2026-09-23:

- **The bug**: at 19:08, *Last hour* showed everything since 10:00, about 16 times
  what the last hour held. *Last 24 hours* showed 35% more than its 24 hours held.
  *Today* returned the same export as *Last 24 hours*: 64% more than today held.
  *Yesterday* covered 48 hours.
- **The two exports agree to the byte**: over the same UTC day,
  `FlowSourceAddrTotals` gave every device the same download and upload as the
  `dst_addr`-keyed details. Over the current hour, the 5-minute buckets summed to
  the hourly one exactly.
- **End to end**: the widget's own code was run against the firewall for four
  ranges in both scopes. It matched an independent recomputation from the raw
  exports to 0 bytes per device.
- **In a browser**, with the dashboard's own jQuery and Bootstrap, the captions,
  the per-day notice and the drill-down note render as described.
- Core's export writes an extra empty column before any field that is zero. It
  only ever hit 0-byte rows, which the widget reads as 0.

**Recent ranges (0.2.0)**, measured on the reference install (Python 3.13)
on 2026-09-24, installed with the bootstrap command from the branch:

- **Matches core's own code**: `flows.py` against core's parser and aggregators
  run once over the live log matched every device to within a
  byte - all traffic for the whole hour 07:00-08:00, internet only for
  07:15-07:45. The largest gap, 0.49 B, is the answer's rounding to whole bytes,
  well inside the under-1-byte pass mark. The unit tests pass on the firewall
  against its own core library.
- **Speed** through configd: Last hour 0.33 s (2 files), Today 0.59 s
  (5 files), Last 24 hours 1.20 s (11 files).
- **Reach**: the log held under 24 hours at the time, so Last 24 hours' internet only
  started at the log, with its note, and all traffic took the hours before it
  from the hourly records. Every record carried ports (all of them in the
  newest file), so the panel's Top ports work.
- **The endpoints**, called from the admin machine, refused bad input with a
  reason: non-digits, IPv6, a zero-padded IPv4, a range starting over a day ago,
  a reversed range. A device panel over a window that began 24 h 15 min ago
  answered.
- **End to end**: the widget's own code, run against the live endpoints, made one
  request per recent range, showed rows equal to the answer in both scopes, sent
  nothing on a scope switch, and captioned each range to the second. A device
  panel opened 400 s after a Last 24 hours load answered. On the dashboard itself
  the captions read right, and the panel still works 6 minutes on.
- **Upgrade and the weekly job**, simulated in scratch roots: the 0.1.2
  installer's first run installs only the new widget and installer (the widget
  falls back), and a second run completes it. The 0.2.0 installer refuses
  `main`'s 0.1.1 tree and changes nothing.
- **Installed files**: all eight, and the generated actions file, byte-identical
  to a dry run of the branch.

Not verified: non-root users, and so the endpoints' Network Insight check; IPv6
(not attributed, by design); multiple WANs; a log that nothing rotates (unit tests
only); and the headless-browser run of 0.1.2, replaced here by the widget's code
against the live endpoints and the dashboard itself.

**Kept log and time zone (0.3.0)**, measured on the reference install
(Python 3.13) on 2026-09-24 and 25, installed with the bootstrap command from the
branch:

- **A whole day matches core's own code**: for Thu 24 Sep, 00:00:00 to 23:59:59,
  `flows.py` against core's parser and aggregators run once over the same files,
  core's and the kept ones (14 files), agreed for every
  device to within a byte in both scopes: largest gap 0.500 B, the answer's
  rounding to whole bytes. The hourly comparison of 0.2.0 agreed as before
  (largest gap 0.490 B). The unit tests pass on the firewall against its own core
  library, core's rotation code included.
- **Speed** through configd: Yesterday 1.29 s (14 files), read from the
  log alone; Last hour 0.20 s, Today 0.38 s, Last 24 hours 1.14 s.
- **Keeping**: at install, each of core's ten rotated files was linked into
  `/var/log/topdevices/` (same inode, link count 2). Core's next rotation was kept
  within 10 minutes, and the log's start stayed where it was. When the log reached
  back 37 hours (core's reach at install, plus the night), its rate of growth put
  its full 51 hours well under the 1 GB cap.
- **The time zone**: the widget's own code, run on New York time against the live
  endpoints, read the configured zone from the firewall and captioned Yesterday
  as that whole local day, `Thu Sep 24 00:00:00` to `23:59:59`, in both
  scopes, with no note, in one request, its rows equal to the answer. Today started
  at local midnight, Last 24 hours read the log, and Last 7 days started at NetFlow's
  oldest daily bucket, Sat 19 Sep 10:00, with a note saying so. Yesterday's device
  panel answered in one request.
- **The endpoints** answered the zone and refused a range starting 50 h 6 min ago
  with the 50-hour message.
- **On the dashboard**, Yesterday, Today, Last 24 hours and Last hour read as
  above in both scopes, with no note, and the Live detail panel grows the widget as
  a device's peers appear.
- **Installed files**: all ten, byte-identical to a dry run of the branch.

Not verified: non-root users; IPv6; multiple WANs; a zone with daylight saving on
the firewall (unit tests only: the reference zone has none); a NetFlow reset, a gap
in the kept log, the 1 GB cap and the free-space floor (unit tests only).

**Uninstall (0.3.1)**, on the reference install on 2026-09-25: installed from the
branch (eleven files, configd restarted for the new action), `configctl topdevices
uninstall dry-run` named the eight paths it would remove, the weekly job and the
configd restart, exited 0, and changed nothing: the widget, its endpoints and the
weekly job were all still there afterwards. The cron page's command list offered
41 commands, `topdevices install` among them and `topdevices uninstall` not. The
uninstaller's tests run it over an installed scratch root as a rehearsal, for real
from its own installed copy, again with nothing left, and with stand-ins for php,
configctl and daemon; ten planted bugs were all caught.

Not verified: a real uninstall on the firewall, and so the deletion of the weekly
job through core's Cron model (the PHP runs only for real; its filters were read
against core's model and the job's stored fields).

**Time zone and 0.3.2**, on the reference install on 2026-09-28. Today, Yesterday and
Last 24 hours were checked against core's own records before 0.3.2: their edges fell
on the firewall's midnights from 7 browser zones, and the hour after midnight agreed
with core's hourly bucket to within 0.0002%. Where they differed, core's database
was the side missing flows: 0.05-0.5% below the raw log over the windows compared, and
the WAN interface's own counters sided with the raw log. 0.3.2 was then installed with
the bootstrap command: the served widget and its metadata are byte-identical to the
release, and the flows and Live endpoints answer as 0.3.2.

**Height (0.3.3)**, in headless Chrome with the firewall's own dashboard code, CSS and
gridstack 10.2.1, a saved layout with a small maximum height, and 20 rows:
dragged in Edit Dashboard, 0.3.2 went no taller than 718 px, its table stopping at
420 px of 918 px of rows; 0.3.3 reaches the full 1,216 px, and at 712 px it scrolls
with the table header on top. In a 1440x800 window at full height, clicking the 18th
and the 20th row opened the device panel beside the row and wholly on screen (0.3.2's
design put it at the table's top, here off screen); its loading placeholder already
sits beside the row, and sorting by name moved the panel with its row. The loading
spinner shows about 150 px below the widget's top, and stays in view (98 px below the
top of what is shown) in a 600 px widget scrolled by 400 px. Installed from the branch
on the reference install on 2026-09-28: the served widget and its metadata are
byte-identical to the branch, the flows and Live endpoints answer as 0.3.3, and the
widget, stuck at its saved height before, was dragged taller and saved: the dashboard
now holds it at the height of all its rows at the time.

**Automated tests** cover the live sampler, the widget's live logic, since 0.1.2
the NetFlow ranges, since 0.2.0 the raw flow log reader, run against core's own
parser and aggregators, and since 0.3.0 the keeper, run against core's own
rotation (see *Tests*).

**Tunnel counters (0.4.0)**, measured on the reference install (OPNsense 26.7.6,
WireGuard in core) over 11 minutes right after installing, against the WireGuard
widget's own per-peer counters read once a minute:

- **Agreement.** A peer moving a large volume in those minutes: TopDevices' Today
  download and upload grew within 0.01% of the counters (Down against the widget's
  "sent to the peer"). A peer moving a few hundred KB: within 0.05%. A peer moving a
  few tens of KB: 13-18% lower, because the samples are a minute old at most and the
  counters were read up to a minute after the last sample; over longer ranges that lag
  disappears in the total.
- **Internet only** came out lower than all traffic for the peers with local traffic,
  and never negative.
- **Unchanged elsewhere.** The totals answer for a past window read before the
  install was byte-identical afterwards for every non-VPN device; a LAN device's
  panel answer carries no tunnel block; Live still lists VPN clients.
- **Cost.** A totals request took 530-600 ms with the first minutes of samples, and
  Yesterday 1.1 s; the sampler logged nothing. The first sample landed on the minute
  after the install, and the first non-zero figures a minute later.
- **Not measured:** the reading cost once 51 hours of samples exist for many peers
  (estimated to stay under 2 s), and a tunnel restart in production.

**Device panel (0.4.1)**, in headless Chrome with OPNsense 26.7.7's own theme CSS,
jQuery and BaseWidget, the widget inside the dashboard's own wrapper, and 20 rows.
The header is 28.5 px tall and the panel opens 29 px down, level with the first row
(half a pixel lower, from rounding), whether row 1, 6 or 18 is clicked and after
sorting by name either way; 0.4.0 opened it 251 px down for row 6. In a 520 px widget
scrolled by 60 to 400 px, the panel stays just under the header, where a sticky
offset of 0, as before, left it beside the header, 29 px higher. The header keeps its
height down to 784 px, the narrowest width with the panel beside the table.

**Connected devices (0.5.0)**, before it reaches a firewall:

- **The rules**, in `tests/test_connected.py`'s 70 tests: the 20-minute window and its
  inclusive edge, the ARP table counted as now against Host discovery's times, IPv6
  keeping a device present, the firewall's own, expired and upstream entries left
  out, internal networks, addresses and names, the groups and their order, the VPN
  rules, the 7-day list and its edge, the visits (the first run, a visit continued and
  a new one after the gap, a pause or a clock gone back starting afresh), the state
  file (its modes, the atomic write, junk read as empty), each case under *When a
  source can't be read*, and `list` and `track` themselves. With `OPNSENSE_CORE` set,
  core's own `list_hosts.py`, run over a scratch Host discovery database, prints what
  `connected.py` reads.
- **The widget**, in `tests/connected_view.test.mjs`'s 24 tests: rows, dots, status
  texts, the time formats (the same day against a day and time), the section (closed
  at first; a click, Enter or Space on its header toggles it and no other key does;
  remembered, kept across a refresh), the groups (each closes by itself, remembered by
  name, junk in storage read as none), the refresh guard and the failure message.
- **Planted bugs**: `tests/mutate.py` plants 23 in `connected.py` and
  `tests/mutate_widget.mjs` 41 in the widget; the tests catch every one.
- **Layout**, in headless Chrome with OPNsense 26.7.7's own CSS, fonts, jQuery and
  BaseWidget, the widget inside the dashboard's own wrapper, 620 px wide, loaded from
  its HTML as the dashboard loads it: names of 25 characters, any IPv4 address, MACs
  and the status texts fit on one line, and the header stays on one. The section and
  each group open and close on a click, Enter and Space, closing a group leaves the
  others as they are, and both stay as left across a refresh. The refresh
  button sits before the link icon and hides with it while the dashboard is edited,
  and two quick clicks make one read.
- **On real data**: over a capture of the reference install's own inputs, the
  connected and seen-this-week lists came out device for device as those of the
  prototype this widget replaces.
- **The endpoint**, run against stand-ins for core's classes, refuses a user without
  *Diagnostics: ARP Table* before asking configd, adds the firewall's time zone, and
  turns an empty or unreadable answer into a failure. Core 26.7.7's own URL matching
  confirms that each privilege reaches exactly the endpoints meant, *Dashboard: Top
  Devices* not this one.
- **Static analysis**: PHPStan at level 9 reports nothing for the three controllers.
  Semgrep's PHP, JavaScript, Python, secrets and security-audit rules, over the new and
  changed files, report two findings, both in `connected.py` and both by design: the
  standard library's XML parser reading `config.xml`, root's own file, as core's own
  configd reads it (`defusedxml` is not in the standard library), and the state
  directory's mode `0o700`, owner-only, as in `keep.py`.
- **Install and removal**: `test_install.sh` and `test_uninstall.sh` cover the four new
  files, the `connected` action, the cron line, the privilege and the widget's
  endpoints, and that the uninstaller removes the cron file before the tracker's state
  and waits for a tracker run under way.
- **On the reference install** (OPNsense 26.7.7, installed from the branch on
  2026-10-27, then again with the status dot half an hour later), read through the API
  three times:
  - the served widget files are byte-identical to the branch, and Top Devices' own are
    unchanged from 0.4.1; configd restarted once, at the first install (the second
    changed no action);
  - the tracker ran every minute from the first minute after the install, with nothing
    in the system log; every device connected then dated its visit "before" that first
    run, and the devices that arrived later showed how long ago they arrived;
  - the connected list matched the firewall's own in every read: the ARP table and the
    WireGuard peers online, with the names from the reservations and leases, and each
    last-seen time Host discovery's newest sighting; so did the seen-this-week list,
    against Host discovery's devices seen within 7 days but not now and the peers by
    handshake, times included;
  - Top Devices' flows and Live answers carry 0.5.0; the list answered in 0.29 to 0.35 s.

**Static analysis (0.3.4)**, on 2026-10-08. PHPStan 2.3 at its strictest level (9),
with OPNsense core 26.7.5's sources on its scan path, reports nothing for the two API
controllers. Semgrep's PHP, JavaScript, Python, secrets and security-audit rules, run
over everything but the tests, report one finding: `keep.py` creating its kept-log
directory with mode `0o700`, which is owner-only, the strictest sensible mode rather
than a permissive one. The Python scripts have no unused functions, imports or
write-only variables; each of the widget's 114 methods and functions has a caller,
and it makes no loose `==` or `!=` comparison.

**The installer was ported to codeload** after the GitHub API's per-file rate
limit locked the sibling `os-parentalcontrol` plugin out entirely. No GitHub API
request is made at all now, and no hop goes through raw's per-edge cache — both
of which silently served stale files here before. The codeload path was dry-run
against the live repo and installed all six files of 0.1.x, all eight of 0.2.0,
and all ten of 0.3.0, byte-identically.

## Tests

    python3 -m unittest discover -s tests -v    # sampler: parser, crediting rules, loop
    node --test tests/live_view.test.mjs         # widget: averaging, lifecycle, watchdog
    node --test tests/netflow_ranges.test.mjs    # widget: NetFlow exports, buckets, windows, captions
    OPNSENSE_CORE=<core checkout> python3 -m unittest tests.test_flows -v   # flows.py against core's parser and aggregators
    OPNSENSE_CORE=<core checkout> python3 -m unittest tests.test_keep -v    # keep.py against core's own rotation
    python3 -m unittest tests.test_connected -v  # connected devices: presence, visits, 7 days, names, failures
    node --test tests/connected_view.test.mjs    # Connected devices widget: rows, status, section, refresh
    python3 -m unittest tests.test_version -v    # one version number in the Makefile, pkg-descr and scripts
    sh tests/test_install.sh                     # installer dry run into a scratch root
    sh tests/test_uninstall.sh                   # uninstaller over such a root: rehearsal, real, repeat
    python3 tests/mutate.py                      # each planted sampler bug must fail the suite
    node tests/mutate_widget.mjs                 # the same for the widget

`tests/test_core_parity.py` compares our pfctl parser with core's own on the
fixture: point `OPNSENSE_CORE` at an opnsense/core checkout, or `CORE_STATES_PY` at
its `states.py`. On the firewall, `python3 tests/parity_live.py` does the same
over the live state table.

With `OPNSENSE_CORE` set, `tests.test_connected` also runs core's own `list_hosts.py`
over a scratch Host discovery database and checks that `connected.py` reads what it
prints.

On the firewall, `python3 tests/parity_flows.py` compares `flows.py` with core's
own code over the live log and times it through configd. Once the kept log reaches
yesterday's midnight it also compares that whole day, which takes a few minutes.

## Removing

Since 0.3.1, as root:

    configctl topdevices uninstall

It removes everything the installer put in place: the weekly *Install/refresh
TopDevices dashboard widget* job under System → Settings → Cron (through core's own
Cron model, then a cron reload), the plugin's cron file (keeper, sampler and connected
devices tracker), `/var/log/topdevices` (each kept file is a second name for one of
core's, so core's log is untouched) and the tracker's `/var/db/topdevices`, both
widgets (`TopDevices.js`, `ConnectedDevices.js`) and their metadata, the three
controllers, the ACL, the scripts directory and the configd actions file, after which
configd restarts by itself a second later. It
touches nothing of core's, and running it twice is harmless. To see what it would do
first:

    configctl topdevices uninstall dry-run

(The bare word, because configctl's own option parser rejects `--dry-run`; run as
`sh /usr/local/opnsense/scripts/topdevices/uninstall.sh --dry-run` the dashes work.)
It leaves the widgets' slots in your dashboard layout (empty tiles until you remove
them there), the browser's saved widget settings, and the bootstrap's `/tmp/tdx` and
`/tmp/td.tgz`. If it cannot delete the weekly job it says so in its output, finishes
the rest, and exits 1: delete the job by hand then, or it fails every Sunday from
then on, its action being gone. Any other step it could not finish is reported the
same way, with the exit status 1. The `uninstall` action has no description on
purpose, so the GUI's cron command list never offers it.

**By hand**, on an install older than 0.3.1: remove the weekly job under
System → Settings → Cron first, or it puts everything back. Then, as root:

    rm -f /usr/local/opnsense/www/js/widgets/TopDevices.js \
          /usr/local/opnsense/www/js/widgets/Metadata/TopDevices.xml \
          /usr/local/opnsense/service/conf/actions.d/actions_topdevices.conf \
          /usr/local/etc/cron.d/topdevices
    rm -rf /usr/local/opnsense/scripts/topdevices \
           /usr/local/opnsense/mvc/app/controllers/OPNsense/TopDevices \
           /usr/local/opnsense/mvc/app/models/OPNsense/TopDevices \
           /var/log/topdevices
    service configd restart

Removing `keep.py` alone leaves the cron line failing silently every 10 minutes and up
to 1 GB in `/var/log/topdevices`; remove all three together, as above.

Rolling back to 0.0.1 with its bootstrap command leaves the live sampler, the
controller and the ACL behind. They are inert without the `live` action, and the
commands above remove them.

To roll back from 0.2.0, pause the weekly job, then run the bootstrap command
with the earlier release's tag: `refs/tags/0.1.1` in the URL, and the
`opnsense-plugin-topdevices-0.1.1` directory. The installed 0.2.0 installer
refuses a source without `flows.py`, so `configctl topdevices install` cannot
go back. `flows.py` and `Api/FlowsController.php` stay behind, inert without
the `flows` actions, which the earlier installer's actions file does not list,
and the commands above remove them.

Rolling back from 0.3.0 works the same way, with that release's tag. `keep.py` and its
cron file stay behind and keep running, harmless: an earlier `flows.py` reads only
core's files. Remove them with `rm /usr/local/etc/cron.d/topdevices
/usr/local/opnsense/scripts/topdevices/keep.py && rm -r /var/log/topdevices`.

Rolling back to 0.3.x rewrites the cron file to one line, so the sampler stops;
`tunnels.py` and the `tunnels.*` day files stay behind, inert (`rm` them if you like).

Rolling back to 0.4.x rewrites the cron file to two lines, so the tracker stops, and
drops the `connected` action and the *Dashboard: Connected devices* privilege. The
widget's files stay behind, so administrators are still offered it, but it cannot read
its list. Remove what stays, as root:

    rm /usr/local/opnsense/www/js/widgets/ConnectedDevices.js \
       /usr/local/opnsense/www/js/widgets/Metadata/ConnectedDevices.xml \
       /usr/local/opnsense/scripts/topdevices/connected.py \
       /usr/local/opnsense/mvc/app/controllers/OPNsense/TopDevices/Api/ConnectedController.php
    rm -r /var/db/topdevices

## Requirements

Reporting → NetFlow must be enabled with local aggregation on, for the
historical ranges. Live needs nothing extra, and neither does Connected devices,
though without Host discovery (on by default) it cannot list the devices that have
left (see *Connected devices*).
