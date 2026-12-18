# etjs development log

What we tried, what we measured and what we decided, newest first. Add an
entry whenever something is learned the hard way, so nobody has to learn it
twice. Measurements include the machine and browser they were taken on.

---

## 2026-12-18 (3): Turning an iPhone no longer flips the game

The game runs on a real iPhone, the first phone that tried it. But the player had to
switch on the rotation lock: after turning the phone, the game was on its side.

Held upright, the page turns the game by a quarter. Whether it has to was decided by
comparing the window's width and height when the browser said "resized". iPhones can
report the old numbers at that moment
([WebKit bug 170595](https://bugs.webkit.org/show_bug.cgi?id=170595)), so the game
stayed turned in a window that was horizontal already. Now `stage.js` asks for the
orientation itself, and looks at the sizes for two more seconds, until the new ones
have arrived.

**Checked** in Chrome as an emulated iPhone, with sizes that arrive 0.7 s late: the old
version stays on its side, the new one is right at once, in both directions.

## 2026-12-18 (2): Esc opens a menu, and Firefox stops flickering

First test between two laptops on one Wi-Fi, Chrome hosting and Firefox as the guest:
hardly any lag. But after Esc, "Click to resume" flickered in Firefox.

**Why.** Our cover came up over the game, so the mouse had "left" the canvas. SDL
reported that as a lost focus, and the engine let go of the mouse. The page took the
cover away, the mouse was "back" on the canvas, the engine wanted it again, and the
cover returned. In a test Chrome ended the loop after one round, because there the
engine got the mouse back. The engine no longer hears `mouseleave`; whether the window has the
focus is what counts on a web page.

**The menu.** Instead of the bare cover, Esc shows: back to the game, copy the invite
link, players and room, the game's own menu. Some browsers show the cursor only once
the mouse moves, and a page can't change that, so the first button has the focus: Enter
goes back, the arrow keys and Tab reach the rest.

Found on the way:

- Firefox gives no page the mouse while one of its questions is open. Ours was "store
  data permanently?", asked for the game files. We don't ask in Firefox any more. The
  files stay, but Firefox may clear them if the disk fills up.
- After three refusals the page gave up on capturing the mouse until a reload. Now it
  keeps trying for 2.5 s per click (browsers refuse for a moment after Esc), says what
  to do, and recovers when a later click works.
- The engine heard the keys typed on the page's buttons and lists. Not any more. It
  still hears the release of a key that was pressed in the game, so nobody walks on.

**The name.** The corner of every page said ET (the icon) and then ETJS. `wordmark.svg`
puts JS, in the icon's letters, right behind the icon.

**Checked** with a script in Firefox 141 and Chrome: one menu and no flicker, every
button, Enter, walking afterwards, a new window size (Chrome), and a 2v2 with a map vote.

## 2026-12-18: A new look for the website, and the sound of the game's menu

**Look.** The home page follows a new design concept: the game's menu in front of a
battlefield, then field orders, classes, maps, hosting, match controls and fair play as
one charcoal page with amber for what can be clicked. The room page, the icons, the
share picture and the README banner match it. `site.css` has what all pages share,
`home.css` the home page, `play.css` the rooms.

Where the concept and the project disagreed:

- It told players to build the game themselves. Rooms work straight from the website,
  so "Create a room" comes first, and building it is a link at the end.
- Its server list was made up. The six maps and their missions stand there instead.
- It left out hosting advice, match controls, the sound switch and the support link.
  They are back, under the old addresses (`#hosting`, `#controls`, `#fair-play`).
- The squad picture showed a black patch: a blend mode only mixes with what is in the
  same stacking context, and the section had its own. `main` is the context now.
- The arrows of outside links were missing characters in many fonts. They are drawn.

The three pictures are AI-generated illustrations, not scenes from the game (NOTICE).
Two were made smaller: the home page loads about 0.6 MB of pictures instead of 1.2,
and those further down only when they come near.

**Sound.** The theme of the game's menu belongs to id Software, so the site can't have
it. But whoever has played already keeps `pak0.pk3` in the browser. With the sound
switched on, the page reads `sound/music/menu_server.wav` (53.6 s, loops) out of that
copy; `pack.js` takes one file out of the zip without loading the rest. Everyone else
hears a short piece of our own, made in the browser. Nothing is ever downloaded for
it. The room page plays it too until the match starts, but not on phones, which need
the memory for the game.

Switching the sound off and on again within 0.9 s used to leave it silent: the delayed
"off" still came. Fixed.

**Checked** in Chrome on the website copy with its security rules: widths from 320 to
1440 pixels, use by keyboard, every link, both kinds of music, and a 2v2 with a map
vote: 60 frames a second, none late. A guest who reloads is back in the match after
about 4 s.

## 2026-12-16 (late night, 3): No more mix of old and new files after an update

After the new logo went live, a browser that knew the site still showed the old one,
with the old styles on the new page. GitHub Pages lets browsers reuse files for ten
minutes, and they had the same names. With game code, such a mix could break a match.

`pages-site.mjs` now adds a version to every address of a file (`site.css?v=…`), in
pages, styles, imports, workers and the engine's files. The engine has its own version,
so a change to the website doesn't download it again. Checked with a browser that had
the previous version saved.

The menu ran off the edge in windows narrower than about 1150 pixels. It has three
groups now (logo, links, buttons) and drops what doesn't fit.

## 2026-12-16 (late night, 2): The host as referee, a check of everything private, a logo

**Referee.** ET: Legacy has referees, so the host only had to become one. The room's
server starts with `g_hostAddress 10.1.1.1`, the made-up address that the host's own
page gives its packets, and whoever has it gets the highest level (`RL_RCON`). The
server writes every player's address itself, so a guest can't claim it.

- *A trap there:* `CompareIPNoPort` compares only as many characters as the shorter
  address has. To it, 10.1.1.1 and 10.1.1.12 are the same, and the ninth guest would
  have been a referee too. The check is exact now.
- The competition rules let players vote for a referee. Rooms switch that off.
- The panel gets its list from the server (`Sys_EmscriptenServerPlayers`), not from
  names guests claim. What the game refuses ("not while warming up") is shown.
- Removing a player also closes their connection and refuses their tab from then on.
  A new tab is a new guest, so there is *Lock the room*.

Checked with a host and three guests: every button, guests trying `/ref`,
`callvote referee`, `callvote kick` on the host and `setu ip 10.1.1.1`; a locked room
against a new and a known guest; still referee after a map restart.

**What was private?** Searched all files, all commits and messages, and the builds:
no addresses, folders or computer names in the repository. Local builds had the
folders of this computer in error messages (never published: GitHub builds its own);
`-ffile-prefix-map` removes them everywhere.

**History.** The author details of all earlier commits were replaced, so commit ids from
before this date no longer exist.

**Support.** Ko-fi is linked from the website, the README and GitHub's Sponsor button. They are
plain links: Ko-fi's own widget would load its script for every visitor.

**Tightened:**

- Guests no longer accept files from a host (`cl_allowDownload 0` in rooms).
- Limits: size and number of waiting packets, connection attempts of everybody
  together, entries in a match report, and name changes are told at most 20 times a
  second.
- Pages send no referrer.
- The GitHub workflows use fixed commits of every action and a fixed emsdk, the tests
  run before the website is published, and the parked server image is only built by
  hand.

**Still true, by design:** players of a room see each other's internet address (that
is what a direct connection is), and whoever has the link is trusted until the room
is locked.

**Logo.** Own artwork: the compass of the game's screen, Allied olive and Axis red
with star and cross, "ET" as a steel stencil. `logo.svg` is for large sizes,
`favicon.svg` the same without details for small ones.

## 2026-12-16 (late night): Faster on slow computers, fresher aim

Asked for: ten times faster. On a computer that already shows every picture its
screen can (60 of 60, 2.4 ms of work each) nothing is left to multiply; the gains
are for slower computers and in how fresh the input is. Host alone on Radar,
Apple M1, Chrome headless 1280x713, 60 Hz, the processor slowed down by DevTools:

| | Published | Now |
| --- | --- | --- |
| Work per picture, full speed | 2.4 ms | 2.2 ms |
| 6 times slower | 5.4 ms | 3.9 ms |
| 10 times slower | 9.5 ms | 7.4 ms |
| 6 times slower, 4 players fighting | 9.6 ms | 7.5 ms |
| Commands per second, 6 and 10 times slower | 60 | 120 |

- *`R_inPVS` took a fifth of the busy time:* cgame asks for hundreds of fixed
  points every picture, and each walked the BSP tree. A small cache remembers
  their leaves.
- *The input frame between two pictures got lost on slow computers:* it was timed
  from the end of the last frame, not its start.
- *Mouse:* browsers hold `mousemove` back until the next picture.
  `pointerrawupdate` comes at once, so the commands in between now aim where the
  mouse is. `mousemove` corrects the sum, and does it all in browsers without raw
  events (Firefox 141 reports 0 movement in them).
- *One pixel of mouse movement is one count,* as in the desktop game. It used to
  be multiplied by picture width / window width: about 1.25 in full screen on a Retina MacBook, and
  different for each picture setting and window size. Aiming there is about a fifth slower now.
- *Vector instructions* (`-msimd128`): a sixth less work in a fight. Needs
  Safari 16.4 or any other browser since 2021.
- *Automatic picture size* (`pace.js`): when pictures are late but the processor
  isn't busy, it draws fewer pixels, down to half the width, and tries more again
  later. If that doesn't help, it goes back. "Sharpest" turns it off.
  With drawing done by the processor (SwiftShader), a third of the width gives 36
  instead of 27 fps, so there it rightly stays sharp.

Checked on a copy of the website with six players in six Chrome windows (3v3): real
mouse and key events, map vote to Oasis, one leaving, one reloading, host leaving.
Also a guest in Firefox 141: 60 fps. Firefox doesn't capture the mouse in a hidden
window, so that step was stood in for. Safari wasn't tested.

A trap in measuring: the `?debug` log on the page causes stutters of its own
(30 ms per line with a slowed processor). Measure without it.

**Phones, parked.** `stage.js` (always horizontal) and `touch.js` (stick, aim,
buttons, menus by tapping) work in Chrome's phone emulation and switch on only
where the main pointer is a finger. No real phone has run them.

## 2026-12-16 (night): First test on two laptops: lag, and leaving

The host's game was fine. The other laptop showed "28 ping" at home and stuttered,
and after disconnecting the host's tab nearly froze.

**Other players stuttered.** The stock client goes back 2 ms after a late update
and ahead 1 ms after one in time, so it settles where about one update in three
is late, and other players stand still until the next. That is fine on a cable,
not on Wi-Fi. The browser client now keeps as much time in hand as 98% of the last
4 s of updates needed (at most 50 ms; `cl_smoothTime 0` is the old way). Guest on
a Pages copy, Apple M1, Chromium 60 Hz, with made-up Wi-Fi (3-11 ms, stalls of
20-60 ms about once a second, 0.5% lost):

| | Pictures in which others stand still | Time in hand |
| --- | --- | --- |
| Before | 5.2-7.1% | |
| Now | 1.4% | 11 ms |
| Now, clean line | 0% | 5-8 ms |

This is a simulation: whether it was the whole cause on that laptop, only a match
report from it can say.

Also changed:

- *Updates leave evenly.* The server ran from a 4 ms timer: 24 or 28 ms between
  updates. It now waits for exactly the next frame, and wakes for each packet.
- *A trap there:* `Com_ModifyMsec` counts at least 1 ms per frame. With several
  wake-ups in one millisecond the server's clock ran 2% fast (40.7 updates/s) and
  every client kept chasing it, 30 ms behind. The match report showed it.
- *Commands of even length.* Input frames ran 8 ms after the last frame whatever
  the screen did: 8, 8 and 1 ms. Now they divide the time between two pictures.
- *Ping* was counted in whole server frames, up to 25 ms too much.

**The frozen tab.** `quit` shut the engine down but left the page with a dead
canvas: 1 picture a second, with the match server and sound still running.
Leaving now loads the page again, the one way that surely frees everything
(tab from 750 to 255 MB, under 1% CPU). A host with friends still in the match is
asked first; meanwhile their own game doesn't draw.
*Trap:* `emscripten_pause_main_loop` ends the program, because nothing else keeps
the runtime alive. A flag does the job.

**Match reports.** Every player's numbers, every 5 s, sent to the host over the
room's own channel and saved as one file; see `docs/HOSTING.md`. No server, no
addresses, no chat. The host accepts only small plain values and at most 6000
entries per player.

## 2026-12-16 (late night): Who can get into a room

Went through the room code as a stranger without the link. Getting in wasn't
possible: offers are sealed with AES-GCM under a key made from the room's code
(79 random bits), and the sealed description holds the fingerprint of the
browser's WebRTC certificate, so only its maker can complete the connection.

Found and fixed around it:

- *Copied messages.* Relays are public, so anyone can send an old offer once
  more. The host closed the guest's working connection as soon as it saw an offer
  it didn't know: a stranger could throw players out. Now each sealed message is
  read once (by its iv), and the old connection stays until the new one is open.
- *Chat that looks like the server's log.* A player could write "Server: oasis"
  and change the map shown in the host's panel. Only whole lines count now.
- *"Duplicate tab"* copied the host's or a guest's memory of the room: two hosts,
  or two tabs taking each other's place. A Web Lock holds the place; the copy
  joins as a new player.

Tested on the Pages copy over real relays, with a third tab recording and
resending everything on the room's topic (also after the host reloaded): nothing
readable, nobody disconnected. Two tabs of one browser can play each other.

Not protected against, on purpose: someone who has the link. They can join, and
could pretend to be the host or another guest while a connection is made. Leaving
out single players would need a lock or ban in the Room panel.

## 2026-12-16 (late night): Rooms made fast, votes fixed

**The focus is now rooms between friends** (1v1 to 6v6, opened by link): quick
to start, smooth to play. Public servers are parked in `docs/BACKLOG.md` and no
longer shown on the website; the code stays.

Measured on an Apple M1, Chromium 60 Hz, host and guest on the same computer,
1v1 on Radar and Oasis:

| | Before | Now |
| --- | --- | --- |
| Create room to in the game (files cached) | ~13 s | ~3 s |
| Map load | 3.1 s | 1.7 s |
| Drawing | ~157 times a second, off the display's timing | 60, in step (gap p99 17.7 ms) |
| Work per painted frame | | 1.5-2.6 ms, p99 3.3 ms |
| Server's longest pause when a round restarts | 560 ms | 80 ms |

In a 15 s fight: no late frame, 40 updates/s from the host (2 KB/s of game data
for a guest) and 125 commands/s back (3.5 KB/s), server 3.4-4.5% of a core.

**What made it slow, in order of effect:**

- *Drawing from a timer.* `r_swapInterval 0` makes Emscripten run the main loop
  from `setTimeout` after any `vid_restart`. The game drew 157 frames a second
  for a 60 Hz display, at the wrong moments. The browser build now always uses
  interval 1; input and network still run at 125 a second between frames.
- *The server reading packs in tiny pieces.* Through WORKERFS every small read is
  a `FileReaderSync` call: 7 s to scan the packs, twice. `server-worker.js` now
  reads 1 MB pieces and keeps them.
- *Looking for files that don't exist.* A map load asks for thousands of files in
  folders before the packs. Emscripten's `stat()` builds and throws an error
  object each time: half of the map load. `Sys_EmscriptenMayExist` looks in the
  file tree first.
- *Two renderer starts for a new player.* The graphics preset was applied after
  the renderer had started. Now before it (`common.c`), with our own choices on
  top in `etjs_defaults.cfg`.
- *Shaders compiled during play.* All 24 are now compiled at the start.
- *Sound from the page's thread.* SDL uses a ScriptProcessor. `sound.js` puts an
  AudioWorklet in its place: 512-sample blocks, checked for gaps during a fight
  (none in 574 samples of the output).
- *Saving settings during a fight.* Only when the mouse is free, on leaving, and
  when the tab is hidden.
- The picture size follows the graphics card (`graphics.js`), and players can
  choose. Software rendering gets a warning with the fix.

**Every vote crashed the server's frame.** `callvote` is the one command in
the game stored as a function of another type (it returns a value, the table
says it doesn't). C on normal processors doesn't mind; WebAssembly traps. The
player only saw "Flood protection: command callvote ignored", because the
worker went on after the error and the same command came again. Fixed with a
wrapper. `-Wcast-function-type` finds these: there is no other in the game code.

Checked with two players: coin toss, swap sides, map vote (the room panel and a
reload follow it), surrender in a running round, pause and resume, host's swap,
start over and next map, host reload with the guest rejoining, settings kept
after a reload, and the GitHub Pages copy with its security policy.

**Choices about the rules.** `etjs1` to `etjs6` come from ET: Legacy's
competition configs. Removed: `sv_cvar cg_autoaction` (it made joining players
change a setting and restart) and server log files. Oasis gets the settings of
`sw_oasis_b3`, the version those configs know.

**Not measured yet:** real internet lines, more than two players, Firefox and
Safari, weak computers. The "5 Mbit/s of upload" for hosts is an estimate: 11
guests x 40 updates x ~700 bytes is about 2.5 Mbit/s.

## 2026-12-16 (night): Rooms, first version

The prototype below is now a feature: `/room/` creates a room (1v1 to 6v6, six
maps, Stopwatch), and its link brings friends in. It needs only the static
website, so GitHub Pages now publishes the game itself.

**Finding each other.** Our own small Nostr client instead of Trystero:
`rooms/schnorr.js` (signatures, checked against the BIP-340 vectors),
`rooms/secret.js` (code to topic and AES-GCM key) and `rooms/meeting.js`. Tried
12 public relays with a new key and 1.8 KB messages:

- All messages passed, in 0.3-0.6 s: nos.lol, relay.primal.net, nostr.mom,
  relay.snort.social, offchain.pub, nostr.bitcoiner.social. These are in
  `config.js`; every message goes to all of them.
- Nothing passed: relay.damus.io, relay.nostr.band, nostr.oxtr.dev,
  relay.mostr.pub, nostr-pub.wellorder.net. relay.nostr.net passed 2 of 6.

Relays don't keep these messages, so a guest repeats its offer every 3 s until
the host answers. Each side sends one message, with all its addresses in it.

**Pure mode works.** The assets pack holds marker files named like the game
code, and `FS_BrowserModuleDir` accepts that pack. The competition rules run
unchanged.

**Rules.** 3v3, 5v5 and 6v6 use ET: Legacy's own. 2v2 comes from the 3on3 rules
and 4v4 from the 5on5 ones. 1v1 also comes from 3on3: ET: Legacy's 1on1 rules
allow only field ops, so nobody could do the objectives of the original maps.

**Latency.** The host's page hands each guest's WebRTC channel to the server's
worker, so guests don't wait while the host's page draws a frame. Where a
browser can't hand it over, the page passes the packets along (tested by force).

**Tested** (one Mac, Chromium, real relays, separate browser profiles):

- 1v1 on Radar: both ready with F3, countdown, round running. 2v2 rules on
  Oasis: the first round's time ran out, sides swapped, round two waited with
  the time to beat.
- Host changes map and format during a match: everyone follows, teams stay.
- Host leaves: guests are told. Host comes back or reloads: they rejoin.
- Four players (one host, three guests): server 3% of a core, at most 3.4 ms.
- All 36 map and format combinations, one after another in one server (node).
- No direct connection possible: the guest gets an explanation after ~35 s.
- The GitHub Pages copy, in a subfolder and with its security policy.

**Not tested:** the internet, Firefox and Safari, a full 6v6, the host's tab in
the background, real movement and fights under load.

**Open:** a relay (TURN) for networks that refuse direct connections; captains
banning maps; giving a player who reloads their team back (they return as a
spectator); 4v4 to 6v6 on Oasis runs 30 minutes a round, because ET: Legacy's
5on5 and 6on6 rules have no entry for it.

## 2026-12-16 (evening): Wolfieyard compared

[Wolfieyard](https://www.wolfieyard.com/) is matchmaking for the desktop game,
in closed playtests: a 3v3 queue, captains ban regions and maps, then a rented
dedicated server starts for that match. It keeps Elo and stats.

Its published source (read, not used) is only a Windows menu for ET: Legacy
2.86.2, GPLv3 like ours: ET: Legacy's `ui` plus about 280 lines that talk to
their website. The matchmaking service and server setup aren't in it. Nothing
in it helps run matches in a browser.

Worth doing in our own way: captains banning maps, Stopwatch as the default,
giving a returning player their team back, one clear status at a time. A trusted
Elo needs a server no player controls, so not for rooms hosted by a player.

## 2026-12-16 (later): Rooms without a server: a player's browser hosts

**New direction (decided by the project owner): free, browser only.** Someone
opens a room, sends a link, and friends play a short 1v1 to 6v6. No rented
server. Renting one (entry below) is parked; only joining the public ET: Legacy
servers needs it.

**A prototype works.** The dedicated server and qagame compile to WebAssembly
(`-DETL_EM_SERVER=ON`, 2.8 MB together) and run in a Web Worker of the host's
tab. Packets go over WebRTC data channels, unordered and without resending,
like UDP. Tried on one Mac with two clients side by side (Chromium):

- Oasis with public rules: both spawned on opposite teams, match running.
- Radar with ET: Legacy's `legacy3` competition rules: warmup, "Press F3".
- The server used 5-7% of one core, at most 2 ms per pass. The guest received
  about 1 KB/s and sent 2.6 KB/s while standing still.

**How it fits together.** `web/public/rooms/packets.js` takes over Emscripten's
UDP socket and gives every player a made-up address. `rooms/server-worker.js`
runs the server; the game packs stay on disk there (WORKERFS). The engine's
network code is unchanged.

**Found on the way.**
- qagame's `vmMain` takes 8 arguments, cgame's and ui's 13.
- XP save and skill rating need SQLite: off in this build.
- The competition configs set `sv_pure 1`, which needs the cgame inside a pack.
  The test used a copy with `sv_pure 0`; the build should pack it instead.
- Two tabs of one browser share an etkey ("Duplicate etkey").

**Not tried:** the internet, other browsers, more than two players, the host's
tab in the background, the host leaving.

**Still needed, all with free options.**
- Exchanging connection details through the room link: Trystero (MIT) uses
  public Nostr relays, no account. Cloudflare Workers' free plan is the fallback.
- A relay for players whose networks refuse direct connections, often put at
  10-25%: Cloudflare Realtime TURN, 1,000 GB a month free. Whether it asks for a
  card is unknown.

**Limits.** The room ends when the host leaves; the host has no lag; a host
could cheat; players can see each other's IP address. ETPro is closed source
and can't be ported: the ET: Legacy rules stand in. The free release has six
maps (Battery, Fuel Dump, Gold Rush, Oasis, Radar, Rail Gun). ET: Legacy has
scripts for Supply, Adlernest, Frostbite, Braundorf B4 and more, but those maps
need permission or a host that allows page downloads.

## 2026-12-16: Which server to rent

Checked on the providers' own pages, for the first public server:

- **Oracle Always Free: start here.** 2 ARM cores, 12 GB and 10 TB out a month
  for nothing. The catches: one account per person; no prepaid, virtual or
  PIN debit cards; no support or SLA; "out of host capacity" can last days;
  accounts idle for 30 days may be suspended. Idle servers are reclaimed only
  if processor, network *and* memory all stay under 20%, so 2 GB of memory is
  a better choice than 12.
- **OVHcloud VPS-1: the paid fallback.** From EUR 3.81 + VAT a month, 2 cores,
  4 GB, unlimited traffic in Europe. That price seems to need a 12-month term;
  comparison sites give about EUR 4.49 month to month.
- Hetzner's cheap plans (CX23, CAX11) are sold out. IONOS VPS S+ is $6.

**Later the same day: IONOS instead.** Oracle refused the sign-up without
giving a reason. Checked in the UK order forms:

- **IONOS VPS S+: the new first choice.** GBP 5 + VAT a month plus GBP 10 once,
  1 core, 2 GB, unlimited traffic, monthly term, UK / EU / US locations. Its
  firewall already allows ports 22, 80 and 443. The form preselects AlmaLinux;
  our installer needs Ubuntu or Debian.
- OVHcloud VPS-1 is only in stock in Madrid (GBP 4 + VAT without a term), a
  detour for players and servers in the UK and Germany.

Moving later is cheap: run the installer on the new server and change
`ETJS_RELAY_URL`. Nothing on the server needs to be kept.

## 2026-12-15 (later): More servers joinable, fewer dead ends

**What the live list looks like:** 98 of about 340 servers are marked
browser-ready (62 on 2.86.2, 20 on 2.84.0, 9 on 2.83.2, 7 on 2.86.0). The
fullest ET: Legacy servers are not among them: two TeamMuppet servers (75
players together at survey time) report version "2.83" and weren't tried, and
Hirntot (about 30) brings its own game code.

**New versions:** cgame for v2.86.0 and v2.84.0, built with
`build-legacy-version.sh` without changes (user approved the sources). The
Client workflow builds them too. The home page labelled servers on older
versions desktop-only although they worked; fixed.

**Which pack decides (`CL_CheckBrowserCompatible`).** A server sends the names
of all packs in its mod folder in search order (`FS_ReferencedPakNames`), not
only used ones. We refused on any unknown `legacy_v...` pack, so servers with
packs left over from updates were refused. PT-ELITE runs 2.86.2 and still has
the 2.85.0, 2.84.0 and 2.83.2 packs. Now:
- the first `legacy_v...` pack decides (forks sort before the official one);
- no such pack means the server has its own build: refused before any download.
  Hirntot (`ht260820_legacy_2.86.0.pk3`) used to fail only after over 100 MB;
- own cgame in another pack next to the official one still shows only after the
  downloads (`Sys_LoadGameDll`), but is reported now.

**Reports** are kept in `ETJS_STATE_DIR/incompatible-servers.json` for a day,
across restarts. Reports for versions we have added since are dropped. The play
page offers the busiest joinable server with a free slot; one click joins it.

**Download bugs found on the way** (engine, `CL_ParseDownload`; the first two
are in upstream ET: Legacy's code as well and worth reporting there):
- *Late redirects.* The server repeats "download from this URL" until it sees
  our answer. A file that arrives faster than that leaves repeats behind: the
  engine took one for the next file's address (wrong file, downloaded again), or
  didn't read the message to its end and failed with "Illegible server message
  255".
- *Files over 32 MB from the game server never finished.* Blocks are 1 KB and
  their number is sent as 16 bits. legacy_v2.84.0.pk3 is 32.7 MB, so every
  2.84.0 server without a download site was affected.
- *`sv_wwwBaseURL` without `http://`* was rejected by our proxy; libcurl accepts
  it.

**Gateway bug:** an idle connection got "400 Bad Request" written to it after
its timeout. Browsers keep spare connections and read that as the answer to
their next request: an empty page now and then. Idle ones are just closed now.

**Tested** (Chromium pane, gateway on this Mac, joined as spectator):

| Server | Result |
| --- | --- |
| [AT] inMemoryofErwin (2.86.0) | joined |
| PL - 3er Public (2.84.0) | joined; 32.7 MB pack from the game server, about 4 minutes |
| Team bunny Scrims #2 (2.84.0) | joined |
| =[G!X=] Originals, wf-gaming.nl, BallerBude (2.86.2) | joined |
| Hirntot (2.86.0) | refused within 10 s, reported |
| wolfieyard.com FFA (2.86.2) | own cgame in `zz_wolfieyard_ffa.pk3`: refused after the downloads, reported |
| Wolffiles #1vs1 (2.84.0, empty) | game starts, then "cl.snap.serverTime < cl.oldFrameServerTime", both times. **Open** |
| PT-ELITE (2.86.2, with leftover packs) | joined; about 11 minutes for two unneeded 30 MB packs |

**Open:** a first visit to a server without a download site takes minutes (about
100-150 KB/s for a 33 MB pack). etjs could offer the official packs itself.

## 2026-12-15: Game files in the browser, website and server apart, deploy image

**Goal:** open the website, pick a server, play.

**Game files (`web/public/game-files.js`):**
- ET: Legacy's mirror also has the loose packs:
  `https://mirror.etlegacy.com/etmain/pak0.pk3` (228,138,631 bytes) and
  pak1/pak2, with `Access-Control-Allow-Origin: *` and range requests. That is
  228 MB instead of the 276 MB archive, and nothing to unpack.
- If the etjs server has the packs (`/data/manifest.json`), they come from
  there as before. If not, the browser gets them from the mirror, checks
  size and SHA-256, and keeps them in Cache Storage. A dropped connection
  continues where it stopped.
- The ET: Legacy team is OK with etjs pointing players at their mirror
  (told to us by the project owner, 2026-12-15).
- First visit: the play page shows id Software's license
  (`assets/ET-EULA.txt`, as shipped with the game) and the button reads
  "Accept & deploy". Nothing is downloaded before that click.
- The license allows free, unmodified copies and forbids modified ones, so we
  don't repack. It would save little: pak0 is 196 MB with zstd -19, 177 MB
  with xz -9e. The big parts are .wav (106 MB packed) and .tga (80 MB).
- The server-side setup page of 2026-12-12 was replaced by this before it was
  committed.

**Join goes straight in** when the packs are stored and a name is saved. The
home page leaves a note in sessionStorage, so a link from elsewhere never
starts a game by itself.

**Website and etjs server can be on different hosts:**
- `web/public/config.js` (`relay`, `gameFiles`) and `site.js`; all site paths
  are relative now, so it works under `/etjs/`.
- `ETJS_ALLOWED_ORIGINS` sites also get CORS on the server list, the
  incompatible-server report and `/dl`. The server's own pages always work.
- `ETJS_RELAY_URL=https://... node scripts/pages-site.mjs` builds the playable
  site; without it, the plain home page as before. The Pages workflow reads
  the repository variable of that name.

**Deploy:** `deploy/install.sh` (Docker, Caddy with automatic https,
`<ip>.sslip.io` if there is no domain), `docs/HOSTING.md`, and workflows that
build the client in CI and publish `ghcr.io/patryk-hd/etjs` for x86 and ARM.

**Fixed:** `build-legacy-version.sh` fetched the release tag from the
submodule's origin. In a fresh clone that is our fork, which has no tags; it
now fetches from upstream.

**Tested** (Chromium pane, M1): site on :8093 under `/etjs/`, separate etjs
server on :8094, packs from a local server on :8096, a placeholder license.
First visit, report of a modified server across sites, map download through
the other host, and a return visit: one click on Join, in the match on
"[ETGold] Official" (oasis) in under 18 s including a small download.
**Not tested before the push:** the image, the installer, the workflows (no
Docker here), and a full 228 MB download from the mirror (headers and the first bytes only).

**After the push:** the Image workflow built the client, passed its checks of
the running x86 image and published x86 and ARM images. Its first run failed:
the root `package.json` makes `gateway` an npm workspace, so `npm ci` in
`gateway/` looked for the lockfile in the root. `npm ci --workspaces=false`
fixes it. The installer still hasn't been run on a real server, and the ARM
image was built but not started.

**"Browser-ready" promises too much.** Of five servers that gave a result, one
could be joined:

| Server | Result |
| --- | --- |
| (L\|GS#1) Legacy Reloaded | `legacy_v2.86.2_goldstars_v1.1.2.pk3`: refused, reported |
| netCoders WarFare | own cgame in `zz_netcoders_noheat_v3.pk3`: refused only after the downloads, **not reported** |
| LinuxGSM, PT-ELITE | list says v2.86.2, pak is `legacy_v2.86.0.pk3`: refused, reported |
| [ETGold] Official | joined |

(Followed up the same day, see the next entry up. The LinuxGSM/PT-ELITE row
was a wrong conclusion: they do run 2.86.2.)

## 2026-12-12: First-run game files setup; browser-first direction

(The setup page described here was replaced on 2026-12-15, before it was
committed.)

**Built:**
- `gateway/src/game-data.mjs`: installs `etmain/pak0-2.pk3` from the free
  2003 release (`et260b.x86_full.zip`, 276 MB, SHA-256 2a8fef8e…).
  - The ZIP's first entry is a Makeself 2.1.5 installer: 401 script lines,
    then a gzip-compressed tar. We unpack while downloading (ZIP → skip the
    script → gunzip → tar) and never run the script. It takes 1.2 s for the
    local file.
  - Only the three packs and the id Software license are kept. Each pack's
    SHA-256 must match the release (they match a normal install).
  - Packs move into place only after the player accepts the license. The
    page shows that license from the download itself.
  - Downloads use plain http/https: Node's `fetch()` crashed the whole
    process (undici `assert(!this.paused)`) when a paused download's
    connection closed.
- `/setup/` page; `/` and `/play/` redirect there while `pak0.pk3` is
  missing.
  - Setup actions are allowed only from this computer (loopback, no
    X-Forwarded-For, Host 127.0.0.1/localhost against DNS rebinding,
    same Origin), and only while files are missing.
  - `ETJS_GAME_URL` overrides the source; `ETJS_PUBLIC_DIR` sets what is
    served.
- Tests: a made-up release with the same layout (4 tests). Download,
  license and decline were tried in the browser; Accept was left for a person.

**Desktop app (Electron):** started, then paused before installing anything.

**Browser-only setup is possible.** A page on any site can read
`mirror.etlegacy.com/vanilla-files/et260b.x86_full.zip`
(`Access-Control-Allow-Origin: *`; tested from patryk-hd.github.io).
Splash Damage's CDN blocks pages. Browsers have
`DecompressionStream('deflate-raw')`/`('gzip')`. So the browser can do
what game-data.mjs does and keep the packs in its own storage, with etjs
never serving game files. We should ask ET:Legacy before sending players
to their mirror (276 MB each; they have since agreed, see 2026-12-15).

**How q3js.com does it:** its repo ships no data, but the site's own asset
server sends the Quake 3 packs to every visitor. QuakeJS did the same with
the Quake 3 demo files.

**Direction (user, 2026-12-12):**
- browser + hosting;
- a self-host option for anyone;
- a ready image to deploy on a freshly rented server.

ET:Legacy publishes `etlegacy/server` on Docker Hub (~76k pulls, updated
2026-12-11). etjs already has a Dockerfile and `docker compose`.

## 2026-12-12: Getting-started guide, honest website

The GitHub Pages site read like a live service (a "Live public servers"
board, counters, "Deploy now"), but nothing is playable there. Now:
- **docs/GETTING-STARTED.md**: tools, Emscripten, clone, build, game files,
  start, play, hosting, troubleshooting. The README links it at the top.
- **Website** (`scripts/pages-site.mjs`): "Not playable online yet" in the
  hero, a "How to play today" section in place of the server board,
  "Get started" buttons to the guide. Each rewrite fails the Pages build if
  its source text in index.html changes. The page served by etjs itself is
  unchanged.

**Fresh-clone test** (clone from GitHub, `npm install`, `make client`, join):
- Found a bug: every server was refused as "modified or unsupported". The
  engine names its version with `git describe`. The submodule is shallow
  (no tags), so the build was "2.86-dirty", not "v2.86.2", and no server's
  `legacy_v2.86.2.pk3` matched. A rebuild of a full checkout would also
  break, since the fork's own commit makes it "v2.86.2_dirty".
- Fix: `scripts/build-client.sh` sets `CI_ETL_DESCRIBE`/`CI_ETL_TAG`
  (read by ETLVersion.cmake) to `v2.86.2` (override: `ETJS_ENGINE_VERSION`)
  and prints the version.
- After the fix the fresh clone joined a live server (Radar Winter) as a
  spectator. Clone ~3 min, build 20 s with cached Emscripten ports.
- Only tested on macOS; the guide marks the Linux and WSL 2 steps untested.

## 2026-12-12: Faster server list

The gateway already polled servers in the background and answered
`/api/servers` from memory (~1 ms when warm). The slow cases were:
- **Fresh start:** the list stayed empty for ~3.6 s (master query fixed at
  2.5 s, then 3 s of replies). The home page then said "Waiting for the
  master server…" and retried only after **30 s**; the play page never
  retried.
- **Page load:** the list request only started once all the page's scripts
  had loaded, and the reply was 67 KB uncompressed.

Changes:
- **Preload:** both page heads have
  `<link rel="preload" href="/api/servers" as="fetch" crossorigin>`.
  `fetchServers()` picks it up: one request per page, started while scripts
  load. On the play page the list arrives before `play.js` does.
  - It uses `cache: 'no-cache'` (was `no-store`), so an unchanged list
    revalidates by ETag (304).
- **Compression:** the list is compressed once per update (brotli q6 /
  gzip): 67 KB → 11 KB.
- **Fresh start:**
  - The master query ends 100 ms after every master has sent its last
    packet, instead of always waiting 2.5 s (~0.3 s from master.etlegacy.com).
  - The first poll publishes what answered within 1 s.
  - `/api/servers` holds requests (max 5 s) until the first list exists.
  - Result: the first page view after a start gets ~322 servers in 1.4 s
    (was: an empty list).
- **Pages:** retry every 2 s while the list is empty or HQ is unreachable
  (up to 15 times on home, 10 on play), then every 30 s.
- **End-of-list marker:** master.etlegacy.com ends its list with `\EOT\0`
  (one zero byte, not three). The parser
  (`parseServerListPacket`) now also refuses to treat a server at
  69.79.84.x (whose bytes spell `\EOT`) as the end: the old parser dropped
  such a server and everything after it. Tests: 19 pass.
- The GitHub Pages copy drops the preload (`scripts/pages-site.mjs`).

## 2026-12-11: On GitHub, with a website

- Repo: **https://github.com/patryk-hd/etjs** (public, user's choice of
  account and visibility).
- Engine changes are committed on branch `etjs/wasm` of the fork
  **patryk-hd/etlegacy** (one commit on top of v2.86.2). The submodule
  follows that branch (`.gitmodules`).
- Website: **https://patryk-hd.github.io/etjs/**, the home page as a
  static copy:
  - `scripts/pages-site.mjs` makes paths relative (Pages serves under
    `/etjs/`) and points "Deploy" to the README quick start.
  - Playing needs an etjs server with game data, which Pages can't provide.
  - `<html data-static>` makes `home.js` show a note instead of the live
    server list.
  - `.github/workflows/pages.yml` publishes it on pushes to `main`.
- Kept local only: `docs/outreach/` (unsent email draft, fan-art notes), via
  `.git/info/exclude`.
- Not published: game data (`*.pk3` is ignored), build output, `.cache/`.

## 2026-12-11: One browser build, several ET:Legacy versions

**Why:** at survey time, 2.83.x servers held **48** of the 114 ET:Legacy
players, against 36 on 2.86.2. A server makes clients run the game code
(cgame) of its own `legacy_vX.pk3`. We can't run its native code, so we ship
our own WebAssembly build of each version.

**Design:**
- One engine (2.86.2), plus a cgame per extra version in
  `engine/legacy/legacy_<tag>/cgame.mp.wasm32.so` (~1 MB, ~370 KB brotli).
- Only cgame must match the server. The UI loads before connecting and is
  reloaded only on disconnect (`cl_main.c`), the same as desktop ET:Legacy.
- `FS_BrowserModuleDir` (files.c) maps a pure pak like `legacy_v2.83.2` to
  that folder.
  - Only plain names `[A-Za-z0-9_.-]` without `..` are accepted, since the
    pak name comes from the server.
  - Downloaded paks sit in `legacy/dlcache`; their game name is
    `legacy/dlcache`. This bit us: the first version only accepted `legacy`.
- `Sys_LoadGameDll` loads from the version folder. `CL_CheckBrowserCompatible`
  only rejects legacy paks we have no build for.
- The page reads `engine/legacy/versions.json` and preloads the listed
  modules. The gateway reads the same file, so the server list marks those
  versions playable: 10 of 12 stock v2.83.2 servers appeared.

**Building old versions** (`scripts/build-legacy-version.sh v2.83.2`):
- Shallow-fetches the tag (user approved; 57 MB of source) into a git
  worktree at `build/src/etlegacy-<tag>`.
- Builds only `cgame` with the tag's own CMake, plus
  `scripts/emscripten-legacy-mod.cmake` via `CMAKE_PROJECT_INCLUDE`.
- Needed for 2.83.2:
  - `scripts/emscripten-platform.h`, force-included: old `q_platform.h` has
    no Emscripten block (OS/ARCH/ID_INLINE/PATH_SEP/DLL_EXT/endianness,
    `CPUSTRING`).
  - Bundled cJSON: `libs` is a git submodule and empty in the tag checkout,
    so it's symlinked to our engine's `libs`; only cJSON is built.
  - One declaration fix by sed in the build checkout:
    `ui_local.h: void trap_FS_Write` → `int`. Otherwise wasm-ld warns of a
    signature mismatch, and a call through it would trap. Same fix as in
    our engine.

**Tested:**
- **SLAUGHTERHOUSE** (38.34.75.175:27960; 2.83.2 game code on a 2.84.0
  engine): 14 MB map download over UDP, "Initializing legacy cgame
  v2.83.2", in game as spectator on saberpeak, ~20 snapshots/s, live chat.
  **Works.**
- **Stock 2.83.2 engine server** (147.135.22.33:27932, Nighthawk): gamestate
  arrives (10 packets, 10.5 KB), cgame loads (map screen shows "legacy
  v2.83.2"). Then the client sends ~100 packets/s and the server sends
  **nothing** until "Server connection timed out". The server lists us with
  ping 999 (never entered the world).
  - From the 2.83.2 server code: snapshots go only to `CS_ACTIVE` clients.
    If our moves reached `SV_UserMove`, a missing `cp` would at least resend
    the gamestate. So the packets are discarded earlier in
    `SV_ExecuteClientMessage`, most likely the `serverId` check
    (old-gamestate path, no resend while `messageAcknowledge` equals the
    gamestate message).
  - Not yet understood: desktop 2.86.2 clients play on 2.83.2 servers.
  - This blocks the big "2.83" servers (TeamMuppet, HELLSBASKET: 2.83.2
    engine, mod version "2.83"). Their pak name is still unknown, so they
    stay marked incompatible.
- **[ETGold] Official** (2.83.2 engine, modified pak): refused as expected,
  but with an empty pak name and a cascade of errors. Fixed, see below.

**Debugging the stall** (same day, second session):
- Built the 2.83.2 dedicated server natively (arm64 macOS) from the fetched
  tag: `build/native-v2.83.2`, server folder `.cache/host283`.
  - The build copy's `ui_syscalls.c` also needed `trap_FS_Write` → `int`.
  - Test-only patch in the build copy: `ETJS_TEST_NO_LAN=1` makes
    `Sys_IsLANAddress` treat every IPv4 client as internet.
- **The browser plays on it:** pack download over UDP, 2.83.2 cgame, in game
  at 20 snapshots/s. It still worked with each of:
  - Nighthawk's settings: `dedicated 2`, `sv_lanForceRate 0`,
    `sv_maxRate 50000`, `g_gametype 6` (map voting);
  - every client treated as internet (rate limits on);
  - 40 ms added each way by a UDP delay proxy;
  - `sv_auth 1` (the server sends `//auth-srv prompt` at connect).
- Ruled out by reading code:
  - Packet encoding: 2.83.2 server decode and 2.86.2 client encode are
    identical.
  - Rate control: clamped 1000–90000, so it can delay but never stop
    snapshots.
  - Login: the 2.83.2 checks only run once a player is in the world.
- A second official internet server, **DaSancti** (37.205.9.214:27960,
  2.83.2, no bots, unpure), stalls the same way. So it isn't Nighthawk's
  bots or WolfAdmin.
- **The official 2.83.2 server works too.** Downloaded
  `etlegacy-v2.83.2-macOS.tar.gz` (user approved; 43.5 MB, etlegacy.com
  file 703, SHA-256 c6f30e7e…2e1a, matches the release page) into
  `.cache/etlegacy-v2.83.2`. Its `etlded`, `qagame_mac` and official pack,
  with Nighthawk's settings: the browser downloads the 31 MB pack, loads the
  2.83.2 game code and spectates at 20 snapshots/s.
- **Conclusion:** the 2.83.2 engine and game code are compatible with our
  client. The stall depends on something only on those internet hosts: their
  Linux builds, settings we can't see, Lua scripts, or the network path.
- Parked for now. Ideas for later:
  - Run the Linux build in a container (`etlegacy/server` on Docker Hub
    ships 2.83.2 images; needs a container runtime here).
  - Ask a 2.83.2 server admin for a server log of one browser join.
  - Compare our client's first packets with a desktop 2.86.2 client's on
    the same server.

**Bugs found and fixed on the way** (engine, `qcommon/files.c`):
- **Unpure servers lost the pak name.** When the server is unpure
  (`sv_pure 0`), ET:Legacy mounts the server's packs from `dlcache` through
  `FS_AddPackToPath`. That gave every pack game name `etmain` and an empty
  name, so our version lookup couldn't see `legacy_v2.83.2` and refused the
  server ("legacy (.pk3)"). It now names packs like the pure path does
  (`legacy/dlcache`, `legacy_v2.83.2`).
- **Never refuse over ui code.** `FS_ReferenceBrowserModulePak` refused
  servers whose pack holding ui code wasn't a version we ship. The browser
  always keeps its own ui, as a desktop client does, so for ui it now only
  marks the pack as used (for the pure check). Since the ui loads, a refusal
  of the game code now shows a normal error box instead of
  "VM_Call: NULL vm" errors.
- Result: DaSancti now loads the 2.83.2 game code; then it stalls like
  Nighthawk.
- Gateway tests: 18 pass.

## 2026-12-11: Internet relay for hosted games

Friends anywhere can now join a game hosted on a home computer, with no
router changes: `npm run host -- --relay https://<etjs site>`.

**How it works** (`gateway/src/relay.mjs`, `scripts/relay-agent.mjs`):
- The host's agent opens one outgoing WebSocket to `/host` on the relay.
- The relay gives the game a **room**: a public UDP port (`ETJS_RELAY_PORTS`)
  on the relay machine.
- Desktop ET:Legacy 2.86.2 players `/connect relay-ip:port` over plain UDP.
- Browser players connect through the gateway as usual. The gateway sees the
  target is a room and hands them to it in-process: no UDP socket, no
  loopback hop.
- Each player gets a client id. Frames on the agent socket are
  `[type u8][id u32][payload]` (0 = datagram, 1 = gone). The agent replays
  each player from its own local UDP socket to the game server.
- A room opens only after the relay sends `getinfo <challenge>` through the
  agent and gets a matching `infoResponse`. So the relay can't become a
  general UDP tunnel.
- `--public` with a relay: the room sends the ET master heartbeats from its
  own port, and `ETFlatline-1` on close. The home server sends none.
- The agent reconnects with backoff and its room token. The relay keeps an
  opened room's port 2 min for it, so the address in invites survives
  short outages. When ports run out, the oldest reservation gives way.
- Downloads: relayed games set `sv_wwwBaseURL <relay>/official`. The relay
  serves `legacy_v*.pk3` from `ETJS_OFFICIAL_DIR` (the official release).
  `/dl` now redirects any download pointing at its own host
  (`/hosted/` or `/official/`) instead of proxying it.

**Limits:**
- An agent connection carrying an `Origin` header is refused (403): web
  pages can't open rooms through visitors' browsers.
- 2 rooms per address, 32 in total, 64 players per room.
- Per player: 300 packets/s, and 10/s for out-of-band queries
  (getstatus/rcon...). The server exempts 127.0.0.1 from its own flood
  protection, since it counts as LAN.
- 4 MB/s per room; the relay drops packets rather than queueing.

**Checked in the engine:**
- The server's "local client" special cases (no challenge, password-free
  host) apply only to `NA_LOOPBACK`, never to UDP from 127.0.0.1, so relayed
  players get no extra rights.
- They do count as LAN: no minimum-ping check and rate forced to LAN. The
  relay's own limits replace the server's flood protection.
- `sv_ipMaxClients` defaults to 0; the host now sets 0 explicitly because all
  relayed players share 127.0.0.1.
- Side effects: IP bans and GeoIP flags don't work behind the relay.

**Found while testing:**
- Node 22's built-in WebSocket fires only `error` (no `close`, readyState
  stays 0) when a connection is refused. The agent retried only on `close`,
  so its first failed retry stopped reconnection. It now ends an attempt on
  whichever event comes first.
- Rooms that never opened were reserving their port, and a closed room
  freed its UDP port only after 100 ms (EADDRINUSE on reuse). Now only
  opened rooms reserve, and the port is freed immediately (after the
  flatline is sent).

**Tested locally** (relay = the dev server with
`ETJS_RELAY_PORTS=27970-27979 ETJS_PUBLIC_HOST=127.0.0.1`):
- Room 127.0.0.1:27970 opened after the probe.
- UDP `getstatus` to the room got `statusResponse`, map oasis,
  `g_needpass 1`, 3 ms.
- The browser joined from the invite link: spectator on Oasis; the server
  logged `ClientBegin`.
- `/dl` → 302 to `/official/legacy/legacy_v2.86.2.pk3` → 200, 34,337,984 bytes.
- Relay killed for 3 s: the host printed "reconnected to the relay
  (127.0.0.1:27970)", and UDP queries worked again.
- `gateway/test/relay.test.mjs`, 6 new tests: UDP path, browser path, the
  gateway still refuses other local ports, query limit, no room without an
  ET server, Origin and per-address caps. Total 18 pass; relay tests passed
  3 runs in a row.

**Not done:**
- No public deployment yet, so there's no real relay URL; tested only on
  this machine.
- wss/TLS comes from the reverse proxy in front of the gateway, same as
  for players.

## 2026-12-11: Where ET players are, switching servers, trickjump

**Snapshot** (master.etlegacy.com, Thursday ~13:00 CET, one moment only;
evenings are busier): 332 servers, **311 humans** (bots excluded).

| mod | servers | with people | humans | share |
|---|---|---|---|---|
| legacy (all versions) | 166 | 18 | 114 | 37% |
| jaymod | 19 | 5 | 62 | 20% |
| silent | 17 | 5 | 54 | 17% |
| nitmod | 51 | 11 | 45 | 14% |
| etps | 1 | 1 | 19 | 6% |
| nq (No Quarter) | 19 | 5 | 10 | 3% |
| etjump (trickjump) | 22 | 4 | 7 | 2% |

- Legacy by version: **2.83: 6 servers, 58 humans**; v2.86.2: 68 servers,
  38 humans; v2.83.2: 11 servers, 3 humans; others ~13.
- Today the browser can join only stock v2.86.2, about **12% of players**.
- A pure legacy server makes the client load the cgame/ui from *its* legacy
  pak, which holds native code only. So each legacy version needs our own
  wasm cgame/ui. They are GPL and built from the version tags.
  **Adding 2.83 would more than double the players we can reach.**
- jaymod, silent, nitmod (about half of all players) are closed source: no
  browser build possible. A Jaymod 2.0.0 source release under Apache 2.0 is
  mentioned on a non-GitHub mirror; unverified.
- No Quarter: no public source found.

**Trickjump: ETJump** (github.com/etjump/etjump):
- C++17, CMake, bundled deps (json, fmt, sqlite, toml11...).
- Active (pushed 2026-12-09); latest release 3.7.1.
- License: most code under the original **ET SDK EULA**, the ETJump modules MIT.
- A browser build means compiling its cgame + ui as wasm side modules, loaded
  when `fs_game etjump`. Ask the ETJump team before distributing builds.
- Hosting trickjump: `etjs host --mod etjump` would use ETJump's own server
  module from their release.

**Switching servers:**
- The in-game server browser works. A master query through the gateway
  returned 4 packets (~387 servers). It lists every mod, so joining a closed
  mod fails with a clear message.
- New **Servers** button (top right, shown while in a game) goes back to the
  etjs list; leaving disconnects cleanly through `pagehide`. Tested: joined
  85.235.65.19:27962, clicked Servers, got the list ("4 of 57").

**Own community servers (q3js style), decision:**
- Yes, later. They run as stock ET:Legacy servers listed on the normal ET
  master, so desktop and browser players mix; no separate walled garden.
- Our servers can add stricter settings (anti-wallhack on, demos, an
  "official" badge).
- Seed with 1-2 well-run European servers rather than many empty ones.
- Not done: no measurement of server locations.

## 2026-12-11: `etjs host`, one command to host a game

**Server program.** Downloaded the official ET:Legacy 2.86.2 Mac archive
(`etlegacy-v2.86.2-macOS.tar.gz`, 46.7 MB, from etlegacy.com, file 789).
- SHA-256 `cabde9456d9bec7f…14a9cc` matches the download page.
- Extracted to `.cache/etlegacy-v2.86.2/extracted/` (git-ignored).
- `etlded` is universal (x86_64 + arm64).

**`npm run host`** (`scripts/host.mjs`):
- Builds `.cache/host/base` from symlinks: the official `etmain` configs and
  `legacy/` folder plus `pak0-2.pk3` from the user's ET install.
- Starts `etlded` (`etl_server.cfg`, `g_gametype 2`, `sv_pure 1`,
  `sv_wwwDownload 1` pointing at our web server's `/hosted`) and the etjs web
  server on `0.0.0.0`.
- Waits for `getinfo` to answer, then prints:
  - the invite link `http://<lan-ip>:<web>/play/?connect=<lan-ip>:<port>&password=<pw>`;
  - `/connect` and `/password` lines for desktop players;
  - an rcon password.
- Private by default: random 8-character password, master heartbeats off.
  `--open` drops the password; `--public` lists the server on the ET master.
- Options: `--map`, `--name`, `--players`, `--port`, `--web-port`. All are
  validated, since they go on the server command line. Logs go to `.cache/host/`.
- Ctrl+C stops both programs; if either one exits, the other is stopped too.

**Gateway changes:**
- `ETJS_HOSTED_SERVERS` lets the relay reach exactly the hosted server, even
  on a private LAN address. `ETJS_ALLOW_PRIVATE` stays 0, so no other
  local addresses are reachable.
- `ETJS_HOSTED_DIR` serves `/hosted/legacy/*.pk3`.
- `/dl` redirects requests for `ETJS_HOSTED_URL` there instead of proxying.

**Invite passwords:**
- `?password=` in a link sets `password` before `+connect`.
- Only `[A-Za-z0-9_-]{1,32}` is accepted (`isValidPassword` in `args.js`),
  because it reaches the engine command line.
- The in-game Invite button keeps the password when you joined through
  that link.

**Tested** in the built-in browser with
`npm run host -- --web-port 8090 --map oasis`:
- Opened the printed link from the LAN address.
- The client was redirected to `/hosted/legacy/legacy_v2.86.2.pk3` (fast
  download) and passed the pure check.
- The password was accepted, then `ClientBegin`; the team selection screen
  showed on Oasis.
- Gateway tests: 12 pass.

**Still to do:**
- Internet friends: the reverse-tunnel relay. Until then, port-forward
  TCP web port + UDP game port.
- Windows/Linux: pick the right official archive.
- Notes: the server log contains client passwords in userinfo (normal ET
  behaviour; the log stays local).

## 2026-12-11: Capture refused, and the hosting build order

**"Click to resume" blocked the game in browsers that refuse capture.**
- The app's built-in browser refuses pointer lock outright
  (`SecurityError: root document not valid`), so the cover could never
  clear. To the user the game looked as if it had not started.
- Now `etjs:capture` carries the refusal error. `play.js` treats
  "root document", "not allowed/supported", sandbox or `NotSupportedError`
  (or 3 failures in a row) as "capture unavailable": the cover stays hidden
  and the game runs with the normal mouse. The engine's relative deltas
  still move the menu cursor.
- A temporary refusal (Chrome's ~1 s cooldown after Esc) keeps the cover with
  "Click again".
- Verified in the built-in pane: the cover never shows, and the menu cursor
  follows the mouse.

**Hosting decision, final order.**
1. `etjs host`: one command on the player's PC runs a 2.86.2 dedicated
   server and prints an invite link. Friends on the same network can join
   at once. Friends over the internet need the reverse tunnel through our
   public relay (next step after deployment).
2. Server kit (Docker, Linux): same server plus gateway plus automatic HTTPS,
   for communities and VPS renters.
3. In-browser hosting: research later.
Joining existing servers keeps the central gateway.

**Server program.**
- The user's installed ET:Legacy (`/Applications/ETLegacy`) is **v2.84.0**
  (`legacy_v2.84.0.pk3`), which doesn't match our 2.86.2 client.
- Options: the official 2.86.2 release from etlegacy.com (Mac archive
  46.7 MB, published 2026-10-11, the same build the public servers report),
  or build from our source.
- A source build's `legacy_v2.86.2.pk3` would hold only Mac cgame/ui, so
  desktop players on other systems couldn't join. Official release
  preferred; it is a download, so asked the user first.

## 2026-12-11: Decision: how people host, join and share

**What q3js does** (from its repo: `game/server/README.md`,
`master/README.md`).
- It does not join existing Quake 3 servers. Its client needs its own QVM
  pak, so it only plays on q3js servers.
- Each server is one container: ioq3ded plus the WebSocket gateway, with the
  game on localhost. The gateway always sits next to the game server.
- Servers send a heartbeat to the q3js master every 5 s; the master
  builds the server list.
- Anyone can run the container as an unofficial "community" server.
  Project-run servers hold a shared secret that enables stats, bans and an
  "official" badge.
- HTTPS pages can't open `ws://`, so q3js points insecure servers at a
  separate HTTP play page.
- The repo says nothing about funding or hosting costs.

**Our position is different.** ET:Legacy already has ~380 native servers in
its master list, and we can join the stock ones. So joining existing servers
stays the main path, and hosting is added beside it.

**Decisions.**
1. **Joining: keep a central gateway (ours), served over `wss` on our
   domain.** It works with an HTTPS site, needs no help from server owners,
   and covers every stock server. Start with one gateway in Europe, where
   most servers are. Later, add regional gateways and pick the one nearest
   to the server automatically.
2. **Sharing: invite links** (done). Next: an optional password in the
   link, and short links.
3. **Hosting for communities and VPS renters: an "etjs server kit".**
   - One Docker image: stock ET:Legacy 2.86.2 dedicated server built from
     our source, plus our gateway, with automatic HTTPS (Caddy, needs a
     domain name).
   - It registers with the normal ET master, so desktop players see it too.
   - It tells our list its `wss` address, so browser players connect
     straight to it: the gateway next to the server. Ping then matches
     desktop players.
   - The kit's gateway enforces bans and per-IP limits itself until
     ET:Legacy can accept a forwarded player IP from a local gateway.
4. **Hosting from your own PC for a few friends: `etjs host`.**
   - One command starts the dedicated server and a small agent that opens
     an outbound WebSocket to our relay (a reverse tunnel).
   - Friends' browsers join through the relay: no port forwarding, and it
     works behind home routers and NAT.
   - The command prints the invite link.
   - Latency is friend to relay to host, fine when the relay is near both.
5. **Hosting inside the browser tab with no install: later research.**
   - Needs the server game code (qagame) compiled to WebAssembly, the
     server running in a Worker (background tabs throttle main-thread
     timers to ~1/s), and everyone tunnelled through the relay.
   - No Omnibot. The host's tab must stay open.

**Rough running costs** (estimates, to check on deployment).
- A player uses about 10–30 KB/s each way. 100 concurrent players through
  a gateway is about 3 MB/s, roughly 8 TB/month if it ran full time.
- Small VPS plans with 20 TB of included traffic cost a few euros a month.
- The bigger cost is game data: first-time downloads of pak0–2 and
  server map packs. Use a CDN with free egress for the static game data;
  GitHub Pages can host only the site, not the pk3s.

## 2026-12-11: Modified servers, list filters, invite links, audio buffer

**Black screen / empty error on some servers.**
- Reproduced on 159.195.205.228:27960, which reports stock `legacy v2.86.2`.
- The server needs `legacy/legacy_v2.86.2_goldstars_v1.x.pk3`: a fork of
  the mod with its own native cgame/ui.
- The pak isn't on its HTTP host (404). The UDP download is refused with an
  empty message, so the player saw `ERROR:` with no text.
- Its code can't run in the browser in any case.

**Fix, engine.** `CL_CheckBrowserCompatible` (`cl_parse.c`) runs right after
the gamestate's systeminfo, before any download. If `sv_referencedPakNames`
has a `legacy/legacy_*` pak other than `legacy_v2.86.2`, it shows a clear
error and calls `Module.etjsOnIncompatible(addr, pak)`. Verified: the error
reads "This server runs a modified ET: Legacy (...)".

**Fix, shared memory.**
- `etjs.js` POSTs `/api/servers/incompatible {addr, pak}`.
- The gateway accepts it only from our origin, only for a `legacy/legacy_v*`
  pak name, and only if that client relayed to that server in the last
  15 min (`Gateway.playedRecently`).
- Flags last 24 h (`ServerBrowser.flag`). The list then shows
  `compatible: false, reason: "modified game code (...)"`.
- Verified: real report 204; a report for a server never joined 403; a
  report from another origin 403.
- The browser also remembers flags locally (`etjs.incompatible`, 24 h).

**Why the status query can't catch these.**
- Surveying all 331 listed servers, some forks advertise themselves
  (`goldstar_game`, `etgold_mode`, ...), but not reliably (the Goldstars
  marker was missing from some replies), and netCoders shows nothing.
- The pure pak list only arrives on connect, so detection on connect plus
  sharing is the robust route.

**Filters** (play page). Search (name, map or address), "With players"
(humans > 0, default on), "Hide full" (default on), and a count ("3 of 57").
Choices are remembered (`etjs.filters`). A server from a shared link always
shows.

**Invite link.**
- The engine reports the server it joined, or '' on disconnect
  (`Module.etjsOnServer`, from `CL_ParseGamestate` / `CL_Disconnect`).
- The page then shows an Invite button that copies
  `<origin>/play/?connect=<addr>`, with a box showing the link if the
  clipboard is refused.
- The address bar is updated too.
- Verified on 15.204.218.180:27850 (custom map uje_goldrush downloaded and
  loaded fine).

**Menu sound/lag.**
- In the built-in pane the menu was smooth: 60 fps, 0.7 ms work, audio
  callback every 21.3 ms (max 22.4).
- SDL's browser audio uses a ScriptProcessor on the main thread with 1024
  samples (21 ms at 48 kHz). Any main-thread hiccup longer than that
  crackles. The mixer already paints 200 ms ahead (`s_mixahead 0.2`), so the
  buffer was the weak point.
- Now `+set s_sdlDevSamps 2048` (~43 ms). Not verified on the user's
  machine; if lag remains, get the Chrome version, display refresh rate and
  whether the cursor or the whole picture stutters.

## 2026-12-11: Keeping the mouse in the game

Desktop ET keeps the mouse captured in game and in its menus; it releases it
only for the console (windowed) and loading screens (`IN_Frame`). In the
browser, pointer lock is also released by the browser itself: **Esc always
releases it** (unless keyboard lock is active), as does switching tabs or apps.
Before this change, only a click on the canvas recaptured it (SDL re-requests
on mousedown), and that click also fired the weapon.

- **The engine tells the page what it wants.** `IN_GrabMouse` (`sdl_input.c`)
  calls `Module.etjsOnMouseGrab(relative)` via EM_ASM when the relative mode
  changes. `manageMouseCapture` in `etjs.js` combines that with
  `pointerlockchange` and fires `etjs:capture` `{ wanted, locked }` on the
  canvas.
- **Resume cover** (`#capture`, `play.js`): shown when `wanted && !locked`.
  The click lands on the cover, not the canvas, so it never reaches the game,
  and it requests pointer lock again (raw movement when supported). After a
  refusal the cover stays up.
- **Full screen** button and Alt+Enter (captured before the game sees it,
  like desktop's shortcut). In Chromium it also calls
  `navigator.keyboard.lock(['Escape'])`, so Esc goes to the game and the mouse
  stays captured; holding Esc leaves full screen. In Safari and Firefox,
  Esc always releases the mouse, and the cover says so.
- A window resize after entering full screen goes through the normal resize
  path (vid_restart at full resolution).

Tested in the built-in browser pane: event sequence wanted on, off during
loading, on in game; the cover and hint appear; the click requests the lock.
**This pane refuses pointer lock entirely**
(`SecurityError: The root document of this element is not valid for pointer
lock`, even with user activation), so the actual lock, raw movement and
keyboard lock must be checked in a regular Chrome/Safari/Firefox window.

## 2026-12-11: Window resize, library reloads, raw mouse, latency budget

**Resize at full sharpness.**
- `followWindowSize` in `etjs.js`: 400 ms after the window stops changing,
  it calls `Sys_EmscriptenResize(w, h)` (`sdl_input.c`). That sets
  `r_mode -1` and the custom size, then schedules a `vid_restart`, the same
  path a desktop window resize takes.
- `r_allowResize 0`, so SDL's own canvas resizing stays out of the way.
- The CSS aspect box (`keepAspect`) covers the moment before the restart.
- Tested: 597x679 to 1000x600 while connected gives a 2000x1200 backing
  at DPR 2, and the game keeps running.

**Bug found: Emscripten never unloads libraries.**
- The first in-game resize failed with
  `CG_SetLerpFrameAnimationRate: Bad animation number: 12 (numAnimations: 0)`.
- `dlclose()` keeps the library, and the next `dlopen()` of the same path
  returns the old instance with its stale globals. The desktop game reloads
  cgame/ui with fresh memory on every vid_restart **and every map change**,
  so a map rotation could hit this too.
- Loading under a new name every time would leak cgame's 68 MB of
  data+bss per reload.
- Fix (`sys_main.c` / `sys_loadlib.h`): `Sys_LoadLibrary` goes through
  `Sys_EmscriptenLoadLibrary`. EM_JS wraps the loader's `getMemory()` to learn
  where a library's memory is. On first load it stores the image up to the
  last non-zero byte (cgame 249 KB, ui 29 KB). On every later load it writes
  the image back and zeroes the rest. The library then starts as fresh as on
  desktop.
- Verified: resize while connected, no error, game continues.

**Raw mouse.** `useRawMouse` in `etjs.js` asks for pointer lock with
`unadjustedMovement: true` (no OS acceleration, as with desktop raw input).
It falls back to plain capture where unsupported (Safari, Firefox), and
refusals no longer produce uncaught promise errors.

**Latency budget (measured, M1 / Chromium, 60 Hz display).**

| Part | Now |
|---|---|
| Engine input/network frames | ~125/s (8 ms), like desktop `com_maxfps 125` |
| Painted frames | display rate (60 Hz here; 120/144 Hz screens get more) |
| Render work per painted frame | ~3.7 ms (headroom for ~250 fps if the display allowed) |
| Gateway hop (local) | well under 1 ms, TCP_NODELAY, no compression |
| Network round trip to the test server (85.235.65.19) | ~260 ms, the dominant cost (distance) |

Next ideas, by value:
1. Run the gateway next to the game servers (server operators, see the
   ET:Legacy email). Then the WebSocket leg is user-to-nearby-host and
   the UDP leg is ~0 ms.
2. WebTransport datagrams instead of WebSocket: no TCP head-of-line
   blocking when packets are lost. Needs an HTTP/3 gateway (Node has none
   built in; Go or Rust).
3. `desynchronized` low-latency canvas (Chromium) to skip a compositor
   frame. Test for tearing first.
4. Render from a worker (OffscreenCanvas) so page work can't delay frames.

## 2026-12-11: Gamma/overbright pass and 125 Hz input frames

**Gamma and overbright.**
- Browsers have no hardware gamma ramp. Before this, `deviceSupportsGamma`
  was false, which also turned off overbright lighting (`tr.overbrightBits = 0`),
  so maps looked dull and flat compared with desktop ET.
- Now `GLimp_SetGamma` hands the game's ramp to `wgl_SetGamma`
  (`sdl_glimp.c`). While the ramp is not the identity, the backend draws the
  frame into an offscreen target and `wgl_Present()` maps it through a
  256x1 lookup texture in one fullscreen triangle. When the default
  framebuffer is multisampled, the target is a multisampled renderbuffer
  plus a blit resolve.
- `deviceSupportsGamma` is true on Emscripten (unless `r_ignorehwgamma`), and
  the "no overbright in windowed mode" rule in `R_SetColorMappings` is skipped:
  the pass only covers the canvas, not the desktop.
- Screenshots read the scene before gamma and get `R_GammaCorrect` in
  software, the same as on desktop.
- Verified: 1 present pass per painted frame, `u_lut` program bound; Oasis
  shows the bright desktop lighting. Cost: inside the same ~3.7 ms frame.
- The canvas has no MSAA now (`SAMPLES` 0); the preset's `r_ext_multisample 4`
  does not reach the WebGL context. Left as is.

**125 Hz input/network frames.**
- Before: one `Com_Frame` per `requestAnimationFrame`, so on a 60 Hz display
  user commands went out every ~17 ms (`cl_maxpackets 125` could not be met),
  mouse input was read at 60 Hz, and movement used 16–17 ms command steps
  instead of desktop ET's 8 ms (`com_maxfps 125`).
- Now the page also runs a timer (`startInputLoop` in `etjs.js`) that calls
  `Sys_EmscriptenTick()`. When a frame is due by `com_maxfps` (clamped 30–250),
  it runs `Com_Frame` with `sys_skipRender` set, so `CL_Frame` skips
  `SCR_UpdateScreen`. Painted frames still come from rAF.
- Measured (60 Hz display): 60 painted + 67 logic frames = ~127 frames/s.
  Paint work median 3.7 ms, p95 4.8 ms.
- Hidden tabs throttle timers to ~1/s, which still keeps the connection alive
  (rAF alone stops completely in a hidden tab).

**Network path, checked, unchanged.**
- The gateway's `ws` sets TCP_NODELAY and has `perMessageDeflate: false`:
  every UDP packet becomes one WebSocket frame, sent immediately.
- Client defaults are already competitive: `cl_maxpackets 125`,
  `cl_packetdup 1`, `rate 25000`, `snaps 20` (the server caps these).

## 2026-12-11: Closing the tab leaves the server

The `pagehide` handler in `etjs.js` calls `Module._Sys_EmscriptenPageHide()`
(`sys_main.c`, exported with `-sEXPORTED_FUNCTIONS`), which runs
`CL_Disconnect(qfalse)`. The engine sends its reliable "disconnect" three
times over the still-open WebSocket. Then the page closes, the WebSocket
closes, and the gateway closes the UDP relay socket.

Test (Baller bots server): `etjs-dev` was listed in `getstatus`, the tab
navigated away, and the player was gone ~3 s later (48/49 players). Before
this, a closed tab held the slot until `sv_timeout`.

Not covered: a browser crash or a killed process sends nothing, so the
server falls back to its timeout.

## 2026-12-11: WebGL2 backend replaces GL emulation

`src/renderercommon/tr_webgl.c` / `tr_webgl.h` (renderer1, Emscripten only).
Built with `-sMIN_WEBGL_VERSION=2 -sMAX_WEBGL_VERSION=2`, without
`LEGACY_GL_EMULATION`. SDL asks for an ES 3.0 context (WebGL2).
`Sys_EmscriptenFrame` calls `wgl_Flush()` after every `Com_Frame`.

Same scene (Baller mlb_bergheim / oasis bots server, Apple M1, Chromium):

| | GL emulation | WebGL2 backend |
|---|---|---|
| Game code per frame | 4.7–104 ms | 2.8–3.1 ms (p95 4–6 ms) |
| Frame rate (pane visible) | 3–12 fps | 60 fps (display refresh), ~5x headroom |
| `useProgram` per frame | ~1500 | ~41 |
| Buffer uploads per frame | ~1500 `bufferSubData` | 1 vertex + 1 index `bufferData` |
| Draws per frame | ~750 | ~340 |

- Weapon and player models are textured now (the white models were an
  emulation bug).
- **Measuring:** a hidden Browser pane throttles `requestAnimationFrame`
  to ~30 Hz. Only trust frame rates while the pane is visible.
- **Fixed during testing:** the config-script block first applied to every
  `.cfg` read, which broke `weapon.cfg` (data in `legacy_v2.86.2.pk3`). It
  now only applies while `Cmd_Exec_f` reads (`fs_execRestricted`). Our
  assets pak now ships ET:Legacy's own `.cfg` files (default, presets), so
  startup presets execute from `fs_basepath`.
- **Fixed:** the render size is chosen at start. A later window resize
  stretched the picture, so the play page now sizes the canvas box to the
  game's aspect ratio (box, not `object-fit`, so SDL's mouse mapping stays
  right).

Still open:
- Follow window resizes at full resolution (vid_restart is slow; maybe
  render to an FBO sized to the window).
- Gamma/overbright pass. Browsers ignore hardware gamma (`deviceSupportsGamma`
  is false), so maps lose their overbright lighting.
- Latency: frames are tied to the display refresh rate; look at
  `com_maxfps`, `cl_maxpackets` and running input/network steps between
  frames.
- Preset `r_ext_multisample 4` overrides our `+set ... 0` (MSAA on the
  canvas). Decide deliberately.

## 2026-12-11: Sound controls, fonts, outreach

- **Game mute:** the loader passes SDL2 a proxied `AudioContext` whose
  `destination` is our own `GainNode`. Suspending the context doesn't work:
  SDL resumes it on every click. Play page: a "Sound on/Muted" button and
  Alt+M (handled in the capture phase, so the game never sees it),
  remembered as `etjs.muted`.
- **Site ambience:** synthesized with Web Audio, no recordings. Wind,
  distant artillery, far-off bursts, and button clicks. Off by default,
  remembered as `etjs.siteSound`, suspended while the tab is hidden.
- **Fonts:** Black Ops One (OFL), Stardos Stencil (OFL) and Special Elite
  (Apache 2.0), unmodified from github.com/google/fonts, in
  `web/public/assets/fonts/` with their licenses. Served as TTF with Brotli
  (fontTools isn't installed for a WOFF2 conversion).
- **Fan art:** nothing usable with a clear license yet; see
  `docs/outreach/FAN_ART.md`. A CC BY 3.0 piece was rejected because it
  redraws the official logo (trademark).
- **ET:Legacy outreach:** draft in `docs/outreach/etlegacy-email.md`.
  It asks about upstreaming, wasm cgame/ui in the official pak, logo and
  artwork use, and a browser-ready server flag.

## 2026-12-11: Performance investigation, download safety, q3js comparison

### Frame rate (Apple M1, Chromium/ANGLE Metal, canvas 1194×1358 at DPR 2)

| Situation | Game code per frame | Time between frames | Effective fps |
|---|---|---|---|
| Main menu | small | 16.7 ms | 60 |
| Spectating, free camera (Baller mlb_bergheim) | 4.7 ms | 83 ms | ~12 |
| Following a player, full HUD | 104 ms | 300 ms | ~3 |

Per frame in game, through Emscripten's `LEGACY_GL_EMULATION`:
~750 `drawElements`, ~1500 `bufferSubData` (1.5 MB), ~1500 `useProgram`,
~3000 `bindBuffer`, ~2400 attribute enable/disable pairs.

**Cause:** the emulation re-uploads client-side vertex arrays for every draw.
It keeps a single temporary index buffer per size bucket
(`GL.getTempIndexBuffer`) and a ring of 64 vertex buffers per size, so buffers
still in use by the GPU are overwritten hundreds of times per frame. ANGLE on
Metal has to wait or copy each time. The long-animation-frame API showed
~140 ms per frame before rendering even starts, with only ~9 ms of script.

Tried in game, no real effect: `r_flares 0; r_dynamiclight 0; r_drawfoliage 0`.

Options checked and rejected:
- `rendererGLES`: OpenGL ES **1** fixed-function, which WebGL can't run.
- `renderer2`: experimental GL3 renderer, unmaintained upstream.
- Emulation tuning (`GL_FFP_ONLY`, `GL_UNSAFE_OPTS`): doesn't change the
  per-draw upload pattern.

**Decision:** write a WebGL2 backend for renderer1 (`tr_webgl.c`):
- one small GLSL ES 3.0 shader with variants compiled on first use: texture
  env modes, two texture units, alpha test, linear/exp fog, portal clip plane;
- draws recorded during the frame, geometry uploaded once per flush, state
  replayed with only the changes applied;
- a flush before anything that reads or changes GPU objects (texture uploads,
  clears, `readPixels`, framebuffer changes, swap);
- gamma/overbright through a final full-screen pass driven by
  `GLimp_SetGamma`, because browsers ignore hardware gamma (this is likely
  why maps look flat and dark);
- `r_flares` off: WebGL2 can't read the depth buffer, and a synchronous
  readback would stall the frame anyway.

q3js uses ioquake3's `renderergl2` on WebGL2 (`-sMIN_WEBGL_VERSION=2`). That
option doesn't exist for ET.

### Rendering defects seen

- Some models render white/untextured (truck on uje_goldrush). Probably a
  GL-emulation texture-unit bug; expected to disappear with the backend.
- MOTD connection to `motd.etlegacy.com:27951` is refused by the gateway
  (not a game server in the master list). Harmless.

### Server list false positives

`85.190.107.14:27960` (netCoders) reports `gamename legacy`,
`mod_version v2.86.2` and the stock version string, but its pure list
contains `zz_netcoders_noheat_v3.pk3` with native cgame binaries, so we
refuse it after connecting. Nothing in `getstatus`/`getinfo` gives this away.
Options: a server-side probe that performs the connect handshake and reads
`sv_referencedPakNames` from the gamestate (needs Huffman, see q3js
`huffman.ts`), or a denylist learned from failed joins (only counted when the
gateway saw that client talk to that server).

### Download safety (end users)

- Mod code is never loaded from downloaded pk3s (basepath only).
- Everything runs inside the browser sandbox. A malformed map can at worst
  break the tab, not the computer.
- Downloads go through `/dl`: `.pk3` only, public hosts, web ports, 512 MB.
  The engine-side fetch has the same cap.
- **Fixed:** `exec` read `.cfg` files from any pak, so a server could ship an
  `autoexec.cfg` that runs on every start. On Emscripten, `.cfg` files are
  now only read from paks under `fs_basepath` (`files.c`,
  `FS_FOpenFileReadDir`). Loose files in the profile still work.
- Known residual: a downloaded pak can still override `ui/*.menu` scripts,
  as on desktop ET.

### q3js security, for comparison

- The gateway is a fixed 1:1 proxy to its own game server, so there is no
  open-relay risk.
- It has a connection cap, packet size cap, idle timeout, ban list and
  trusted proxy hops.
- It has no Origin check and no CSP, and its nginx config sets
  `Access-Control-Allow-Origin *` and `nosniff`.

Our relay reaches third-party servers, hence the master-list allowlist,
private-address blocking, Origin checks and per-client limits.

---

## 2026-12-11: Hardening pass

- **Command injection:** `Com_ParseCommandLine` splits on `+` even inside
  quotes, and `;` separates commands. `/play/?connect=1.2.3.4;unbindall`
  would have run commands. Now `web/public/args.js` sanitizes names and
  validates addresses, with tests in `gateway/test/security.test.mjs`.
- **CSP:** `script-src 'self' 'wasm-unsafe-eval'`, no inline script or
  style. Verified in game: zero violations.
- **Compression:** Brotli `etl.wasm` 2.48 MB → 0.90 MB.
- **Gateway attack test:** no Origin → 403, cross-site → 403, unlisted
  server → 403, 20 sockets → 4 rejected with 429 (per-client limit 16),
  8000-byte packet → closed with 1009.
- Engine starts compiling while game data downloads; pk3s stream into a
  preallocated buffer and are handed to the filesystem without a copy.

## 2026-12-11: Safari kept asking for "Input"

Emscripten's default stdin calls `window.prompt()`. Fixed with
`stdin: () => null` and `+set ttycon 0`.

## 2026-12-10: First live connection

See `STRATEGY.md` section 10. Black screen causes: WebGL1 needs the texture
internal format to equal the data format (`GL_RGBA`), 16-bit indices,
`GL_ENABLE_GET_PROC_ADDRESS=0` plus an `eglGetProcAddress` stub. The
"Unpure client" error was fixed by referencing `legacy_v2.86.2.pk3` for
cgame/ui.
