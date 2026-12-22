# Changelog

What changed in each release. Versions follow [semantic versioning](https://semver.org).

## 1.5.0 (2026-12-22)

Vertical videos you can see before you export them.

- **Fill and follow:** in the Background tool, the recording fills a 9:16 or square canvas and the view follows your
  cursor and zooms across it, right in the preview. The export sheet's **Preview it on the canvas** turns it on.
- **Zooms that fit a vertical frame:** an automatic zoom goes in only as far as what it frames still fits, and it reaches
  controls at the very edge of the recording, which used to be cut off. In projects made before this version, press
  **Redo auto zoom** once.
- **Redo auto zoom keeps your changes:** a zoom dragged or resized on the timeline is yours now, and stays. New zooms no
  longer land on top of ones you changed.
- **For agents and the command line:** `export_project` takes `follow` and `shotmaxxing export` takes `--follow 9:16`;
  `style_project` takes `fill`. `plan_zooms` and `shotmaxxing zoom` no longer remove zooms made by hand, and a take
  script's vertical and social presets fill the frame.

## 1.4.0 (2026-12-19)

Shotmaxxing runs on Linux. One version now covers macOS, Windows and Linux.

- **Linux, on X11 and Wayland:** record a screen, a window or an area with the computer's sound, a microphone and a
  camera, then edit and export as on the other two. It comes as a .deb, an .rpm and an AppImage, for 64-bit Intel,
  AMD and Arm.
- **Agents film on Linux too:** Claude Code, Codex, Cursor and the others press buttons, fill in fields and type in
  your app, with the same take card, the same plan to approve and the same Esc three times to stop.
- **One install line for Mac and Linux:** `curl -fsSL https://shotmaxxing.app/install | bash` picks the right package.
- **Frames on Windows:** the MacBook, monitor and browser frames from 1.3 are in the Windows build now.

## 1.3.0 (2026-12-12)

- **Frames:** put a dark MacBook, a desktop monitor or a browser window around a recording or a screenshot, at the
  top of the Background tool. The frame takes the recording's own shape, so nothing is cropped, and it moves with
  every zoom as one piece with the recording.
- **Your page in a clean browser:** around a recorded browser window, the Browser frame shows just the page, with the
  site in its address bar. You can type any address you like.
- **Picked for you:** whole screens start in a MacBook (a monitor when they're extra wide, or on Windows) and browser
  windows in a browser. Turn it off with Pick a frame automatically in Settings.
- **The MacBook's notch** can be turned off, and starts off around a window so it never covers the toolbar.
- **For agents:** `style_project` sets the frame, the notch and the address.

## 1.2.0 (2026-12-08)

Shotmaxxing 1.2: an editor that feels like a Mac app, a much more capable timeline, and Edit by prompt.

- **Feels like a Mac app:** trackpad taps and soft ticks when things snap, a pop when an export is done, J/K/L
  shuttle with frame steps, a timecode preview under the pointer, a sideways swipe that scrubs with momentum, a pinch
  that zooms round the playhead, edges that stretch and spring back, and a force click to jump. A Mac menu bar for
  the editor, undo that names the edit, a full-screen preview, and windows that reopen where they were.
- **After an export:** share it (AirDrop, Messages, Mail), drag it out into Finder or Slack, watch its progress on the
  Dock icon, and get a notification when you're elsewhere. Finder shows each project as one file with a picture of
  the video, Space previews it and Spotlight finds it.
- **The timeline ripples:** a cut closes up and a marker on the seam brings the part back. Freeze frames, parts that
  play backwards, speed per part, picking several things at once, and idle parts (long typing, pages loading) sped
  up 2× to 8×, never over your voice.
- **Chapters:** press M to mark one, name it on the ruler, copy them for a YouTube description; exported MP4s carry
  them too.
- **Zooms by hand:** a framing box on the preview, its own motion (fast, soft, slow or a cut), following the cursor
  per zoom, a spotlight and points the camera travels to.
- **Blur private text:** email addresses, phone numbers, keys and card numbers found on screen and blurred, following
  them as they move. Two more click styles: Rings and Pulse.
- **Even loudness:** every export is measured as YouTube does and set to -14 LUFS, and music dips under speech.
- **Transcript:** everything you said as text. Select words and press Delete to cut them from the video, and remove
  every "um" and "uh" in one click. Captions leave the hesitations out.
- **Camera bubble:** changes over time glide it to another corner, another size or out of sight, and Blur
  background keeps you sharp and blurs the room behind you (on the Mac).
- **Export:** vertical and square videos follow the action across a wide recording, several destinations go out at
  once, and a GIF lands on the clipboard ready to paste (Copy as a GIF in the command palette).
- **Brand:** a title card before the recording and one after it, in your colours with your logo. Save the look as
  your brand and other projects start with it.
- **Edit by prompt:** say what to change and Claude Code makes it on a copy of the project. You read what changes
  before applying it, and undo takes it back.
- **Fixed:** exports from the release build lost their sound when it was longer than four seconds.

## 1.1.2 (2026-12-08)

- **The end screen on the timeline:** the playhead runs on into the end screen as one line, ruler and all, and
  dragging along the ruler scrubs through it.
- **A stronger logo on the end screen:** solid white on a dark disc, a little larger, so the dots behind it no longer
  show through.
- **A larger badge** on free exports and in the preview.
- **Restoring a cut** shows the same undo arrow as Undo.

## 1.1.1 (2026-12-08)

- **Clearer free exports:** without a license, the export sheet starts on a "Free export" choice at 480p and 30 fps.
  The full-size video choices show a lock and can't be picked, instead of quietly exporting at 480p. GIFs and still
  images stay open, at up to 480p.
- **A photo behind new recordings:** new projects start on the Coastline photo, lightly blurred, in place of the
  blue gradient. Saved projects keep their background, and every gradient is still in the picker.

## 1.1.0 (2026-12-08)

Shotmaxxing is free for good: without a license, exports come out at 480p with a Shotmaxxing badge and end screen.

- **Free exports:** without a key, every export works, at up to 480p and 30 fps, from the app, the command line and
  agents. The trial no longer locks exporting, and the app no longer closes itself off when the 14 days are up. A
  license lifts the size limit and the marks.
- **A badge that moves:** in place of the diagonal "trial" watermark, free exports carry the logo and "Shotmaxxing" in a
  corner, fading over to the next corner every 5 seconds. The preview shows it too.
- **"Shot with Shotmaxxing" end screen:** 3 seconds after the recording, with the landing page's lime horizon of dots,
  the logo and the site. Music plays on under it and fades out. It's a clip at the end of the timeline: click it to
  see it, and with a license select it and press Delete (or its ×) to take it off, or put it back later. Exports
  from the command line and agents show a still version.

## 1.0.0 (2026-12-06)

Shotmaxxing 1.0: a tidy Shotmaxxing folder, much freer trimming, and agent takes that look like a person did them.

- **A tidy folder:** projects now live in **Movies/Shotmaxxing/Projects** and finished videos and pictures in
  **Exports/Screen recordings** and **Exports/Screenshots**, for recordings made in the app, from the command line and
  by agents. The first time 1.0.0 opens, it moves the projects and exports already in Movies/Shotmaxxing into place;
  a name that's taken gets a number, and nothing is replaced. A folder you chose in Settings stays as it is and gets
  an Exports folder of its own.
- **Cut before or after the playhead:** new buttons beside Split cut everything in the part before the playhead (Q)
  or after it (W). Split stays on S.
- **Zoom the timeline:** ⌘-scroll or pinch over it, use the buttons in its corner, or press = and -; \ fits the whole
  recording again. Zoomed in, it scrolls sideways and keeps up with the playhead while playing.
- **Trim to the frame:** trim handles are wider and always showing, show the time to the hundredth as you drag, and
  snap to the playhead, clicks and other cuts. Hold ⌥ to drag freely.
- **Delete any stretch:** drag across the Clip lane, or mark it with I and O, then press Delete. Every cut shows as a
  dashed gap with its length: click it to bring that part back. The bar under the preview shows the finished length.
- **New look for new recordings:** the Ocean wallpaper and a bigger cursor (2.2×). Projects you already have keep
  their own.
- **Agent takes look human:** a long move stops just short and finishes with a small correction, clicks land a few
  points off a button's exact centre, no two pauses or keystrokes are timed alike, typing pauses now and then before a
  word, and long scrolls speed up and slow down.

## 0.5.0 (2026-12-05)

Shotmaxxing is now a paid app: one payment, yours to keep, after a 14-day trial.

- **A 14-day trial:** everything works for 14 days without a key, except exporting, and the editor's preview carries
  a watermark. Each time the app opens during the trial, it says how many days are left, with **Buy a license** and
  **Continue trial**. When the trial ends, the app asks for a key before it opens.
- **License keys:** buy at [shotmaxxing.app/buy](https://shotmaxxing.app/buy) and Dodo Payments emails a key. Paste it
  in the sheet that opens on Export, or in **Settings › License**. One key works on up to 3 computers; **Remove from
  this computer** frees a place for another one. The key is checked online now and then; offline, it keeps working
  for 30 days.
- **Agents and the CLI:** exporting from the command line or over MCP needs a license too.
- **Where to get it:** builds, the changelog and issues are now in
  [subh05sus/shotmaxxing-releases](https://github.com/subh05sus/shotmaxxing-releases). Updates from 0.4.0 arrive as
  before.

## 0.4.0 (2026-11-30)

A smart spotlight, more and smarter zooms, trimming and cropping, and smooth playback on Windows.

- **Smooth playback on Windows:** the editor's preview played at about 4 frames a second on Windows, new recordings
  too, because it asked the video to jump to the playhead on every frame. It only jumps when you scrub or skip now.
- **Smart spotlight:** turn it on in the Cursor panel to dim the rest of the screen and outline the control under the
  cursor, with a label such as "Button · 142 × 44". It can show through the whole video or only in the parts you add
  from Annotate, and **Dim the rest** and **Name the control** change how it looks. The export matches the preview.
  Recordings made before this version don't know which control was where, so the panel says so.
- **Smart spotlight while recording:** the Spotlight switch in the record dialog, or the setting, shows it live on
  screen as you record. It stays out of the video; the project starts with the spotlight on instead.
- **More and better zooms on Windows:** Windows recordings now note the control you click, the field you type into and
  the control under the pointer, as Mac recordings do, so zooms frame the control itself.
- **Smarter zooms:** a click frames the control under it, and resting on a control can zoom to it. **How often** in
  the Zoom panel chooses Calm, Balanced or Lively. Cursor sway is on by default.
- **Trim, crop, split and delete:** drag a part's edge on the timeline to trim it, and drag it back to bring the cut
  back. **Crop** (C) crops the whole video or one part, free or in a fixed shape. Split (S) and Delete part
  (Backspace) have buttons in the bar under the preview; deleting closes the gap, and Undo brings it back.

## 0.3.3 (2026-11-27)

A fix for Windows, where recordings played back at about 4 frames a second.

- **Smooth recordings on Windows:** the picture in the editor and in exports moved at about 4 frames a second while
  the cursor and clicks stayed smooth, because each frame waited on the encoder, and the encoder converted it on the
  CPU first. Frames are now converted on the graphics card and handed to the encoder without holding capture up, so a
  recording keeps the screen's pace, up to the frame rate you chose. A computer without a hardware video encoder
  records at about 1080p so it stays smooth. If the computer is too busy to keep up, the newest picture is kept and
  the editor says how many frames were dropped.
- **The log says more about recordings:** which encoder Windows used, the size recorded, and each recording's frame
  rate, to send along if a recording still stutters.

## 0.3.2 (2026-11-18)

A fix for Windows, where Shotmaxxing closed as soon as a recording started.

- **Recording works on Windows:** with **System audio** on (as it is unless you turn it off), starting a recording
  ended the app straight away on Windows 10 (version 2004) and later. Setting up the recording of the computer's sound
  freed the same memory twice. It's freed once now, and the computer's sound is recorded, still leaving out
  Shotmaxxing's own sounds. Found and checked on a Windows machine that records a window, its sound and clicks the
  way the app does.
- **A log file:** Shotmaxxing now notes what it does as it runs, including any crash and where it happened, in
  `%LOCALAPPDATA%\Shotmaxxing\logs` on Windows and `~/Library/Logs/Shotmaxxing` on a Mac. **Settings → About → Show
  log file** opens it, to send along when you report a problem.

## 0.3.1 (2026-11-17)

A fix for Windows, where the New screenshot and New recording windows froze, and Shotmaxxing now updates itself.

- **Windows no longer freezes on a new window:** opening New screenshot or New recording (and the editor and the
  recording pill) from inside the app stayed white and took Shotmaxxing to Not Responding, because
  Windows' web view can't build a window from where the app asked for it. Windows are now built from the right place on
  every system. Install 0.3.1 over 0.3.0 with the same installer or install line; your projects and settings stay.
- **Shotmaxxing updates itself:** it looks for a new version at launch and every six hours and downloads it quietly.
  **Update to …** appears at the bottom of the sidebar and opens what changed in every version since yours, with
  **Restart to update** (which waits while you're recording or exporting), **Later** and **Skip this version**.
  Downloads are checked against Shotmaxxing's own signing key before they're installed. **Settings → About** shows the
  version and has **Check for updates**, and the first launch of a new version shows what's new.
- **Agents can style everything the editor can:** `style_project` now sets a built-in photo, a picture file, a solid
  colour or a gradient behind the window, the background blur, and the cursor's style, visibility, click effect, click
  bounce, bounce speed, sway and motion blur.
- **Drop a picture on the editor** while the Background panel is open and it becomes the background.
- **Recent colours and gradients:** the ones you make come back under Recent in the Color and Gradient tabs.
- **Photos you can share:** the seven bundled pictures that came from Apple and Oppo wallpapers are gone, replaced by
  three original ones (Lime haze, Ocean mist and Plum dusk), so there are 20.
- **A fix for starting up:** the app no longer mistakes a socket that's closing for another Shotmaxxing already
  running.
- **New screenshots** of the 0.3 editor in the README, the guides and the press kit, with one of the Cursor tool.

## 0.3.0 (2026-11-17)

Cursors and backgrounds, made to look the way you want: eight cursor styles with sway and a click bounce, and photos,
colours, gradients and a blur behind the recording, all exported exactly as the editor shows them. Agents get along
better too.

- **Eight cursors, picked from tiles:** macOS, macOS white, Windows, Outline, Dot, Ring, Bold and Hand. The editor and
  the export draw them from one shared shape file, so what you pick is what you get. A **Show cursor** switch hides
  it from the whole video.
- **Cursor sliders:** Size, Smoothing, **Motion blur** (now an amount rather than on or off), **Sway** (the cursor
  leans into fast sideways moves), and with the Press click effect, **Click bounce** and **Bounce speed**. Sliders are
  new too: one bar that fills to the value, with the label and value inside it; click the value to type one.
- **Backgrounds as Image · Color · Gradient:** 24 photos and abstract wallpapers that ship with the app, **Upload
  custom** for your own PNG, JPEG or WebP (copied into the project), any solid colour from a picker, a hex code or
  swatches, the gradient wallpapers, and **Make your own** gradient from two colours and an angle. Picking a tab puts
  its background on at once, and it remembers what you chose there last.
- **Background blur:** softens whatever is behind the recording, up to 40 px at 1080p, the same Gaussian in the
  editor and the export. It sits right under the tabs.
- **Choosing Windows on a Mac exports the Windows cursor:** projects used to save that choice as "native", which drew
  the Mac arrow.
- **Panel controls keep their height:** in a long panel, the tabs, buttons and sliders were squeezed thinner than they
  should be, and sliders could vanish below the photos.
- **Agents take turns:** a take requested while another agent's is on the card now waits up to two minutes for its
  turn instead of failing with "busy". A request the app hangs up on at once, because it was starting or quitting, is
  asked once more.
- **`plan_zooms` works in Claude Code:** its reply was a bare list, which Claude Code rejects as malformed. Every tool
  now replies with a JSON object.
- **Website:** a new hero, "Beautiful screen recordings, by you or your AI.", with a video for recording yourself and
  one of Claude Code filming a demo; comparison pages (Screen Studio, Recordly, Loom, Cap), use-case pages and a press
  kit; share images, a sitemap, llms.txt and structured data for search and answer engines.

## 0.2.1 (2026-11-16)

Permissions that stay: Shotmaxxing sees each one as it is, and from this release on macOS keeps them when Shotmaxxing
updates. After updating to 0.2.1, turn Screen Recording and Accessibility on once more (the first entry says how).

- **Permissions carry over between updates:** the macOS app in every release is now signed with one fixed identity.
  It's self-signed, so it costs nothing and needs no Apple account. Before, each build was signed ad-hoc and looked like a
  new app to macOS, so after an update the switches in System Settings stayed on but no longer counted. 0.2.1 is the
  first build with the identity, so macOS sees it as new one last time: in System Settings › Privacy & Security,
  select Shotmaxxing under Screen & System Audio Recording (Screen Recording on macOS 14) and under Accessibility,
  remove it with the − button, then choose Allow in Shotmaxxing.
- **Install in one line:** `curl -fsSL https://raw.githubusercontent.com/subh05sus/shotmaxxing/main/install.sh | bash`
  on a Mac, and `irm https://raw.githubusercontent.com/subh05sus/shotmaxxing/main/install.ps1 | iex` in PowerShell on
  Windows. Each downloads the release, checks its SHA-256, installs it and opens it, without the "Not Opened" dialog
  on the Mac or the SmartScreen warning on Windows. The same line updates it. The [README](README.md#install) leads
  with them.
- **Homebrew:** the app the cask installs opens on the first click too, and the cask no longer makes Homebrew warn
  about its `depends_on macos:` line.
- **Setup sees permissions as they are:** Screen Recording turned on while Shotmaxxing is open shows as on, with a
  Reopen button (macOS gives it to an open app only after a reopen), and reopening comes back to the same step of
  setup. A switch that stays off after a trip to System Settings gets a note on what else to try, Allow always opens
  System Settings for Accessibility, and setup can go on without Screen Recording: the practice take then shows how
  to turn it on. The record dialog offers Reopen too, and its Screen Recording message says to reopen Shotmaxxing
  rather than to try again.
- **A notice when macOS forgets:** when Screen Recording worked at an earlier launch and doesn't now, Shotmaxxing says
  so once at launch, and Fix opens setup's Permissions step. The first launch after updating from 0.2.0 or earlier,
  which didn't note whether it worked, says once that Screen Recording is off for this version, when it is.

## 0.2.0 (2026-11-16)

The second preview: agents plan their takes from your app's code, a red switch lets them film without asking, the
first launch is new, and Home gets one search.

- **The logo builds itself on the first launch:** a point of lime light draws the ring, the blades swing in and
  click shut, light fills the icon, and the view flies through the lens onto the welcome. Any key or click skips it;
  Reduce Motion gets a fade, and Low Power Mode goes straight to the welcome. Every later start plays a short version.
- **Setup is a set of full-window scenes:** each step has big type and one action, the view pans from one step to the
  next, and dots replace the stepper. The welcome plays a 10-second show of a sign-up page recording itself (a click,
  an auto zoom that says why, the take saved). Each permission acts out what it allows, and agents that aren't
  installed share one line instead of a row each. Finishing closes the shutter and opens it on the Library.
- **Content packs:** add wallpapers and looks from a JSON file in Settings → Content packs. They show in the editor's
  Background tool, a look applies its settings in one click, and projects keep a copy of the wallpaper they use.
  `shotmaxxing pack check` and `pack list` check and list packs, and agents can choose pack wallpapers.
  [How to make one](docs/content-packs.md).
- **One search in Home:** the top bar's field filters the Library as you type and lists the matching recordings and
  actions under it, so Enter opens the first match or runs the highlighted action. ⌘K jumps into it; the Library's
  own filter is gone, and the editor keeps ⌘K as its palette.
- **Record and Screenshot float:** they sit in a pill at the bottom of the Home window, with their shortcuts, instead
  of in the top bar.
- **Agents plan from the code:** an agent working in your app's code learns the flow there, writes a plan in plain
  steps for you to check, tests each step against the screen, then films it. The take card shows the plan. The new
  `check_take` tool and `shotmaxxing take check` look up every target of a take script on screen and suggest what to
  try instead of any that would stop it, and the `plan-demo` prompt (`/mcp__shotmaxxing__plan-demo` in Claude Code)
  walks an agent through the whole routine.
- **Allow everything:** a red switch in Settings › Agents and on the Agents page lets agents film without the take
  card asking, until you turn it off or quit. It covers requests that come through the `shotmaxxing` command, as
  agents' do; stopping a take, password fields and the take card work as before. The menu-bar icon and the take card
  show a red dot while it's on.
- **A red edge** goes round every screen while an agent's take moves the pointer and types. It lets clicks through and
  stays out of the recording.
- **The installers have their own pictures:** the disk image window shows dragging Shotmaxxing to Applications and
  how to open it the first time, and the Windows setup and `.msi` pages are drawn in the app's colours.
- **Homebrew:** `brew tap subh05sus/shotmaxxing https://github.com/subh05sus/shotmaxxing`, then
  `brew install --cask subh05sus/shotmaxxing/shotmaxxing`. winget manifests are ready to submit.
- **Fixed:** with the Light theme on a Mac in Dark Mode, the sidebar stayed dark and its labels were unreadable. The
  window material, menus and dialogs now follow the theme chosen in Settings, from the first frame of the next launch.
- **Fixed:** an app with two full-screen windows (Chrome on two Spaces, say) showed only one of them in the picker,
  and picking a window on another Space could fail with "no picture came back". Every full-screen window is listed.
  Picking one asks macOS for that window rather than its app's front window and, when Shotmaxxing may use
  Accessibility, raises it above the app's other windows, asking again if the Mac lands on the app's other Space. A
  picture that still fails says why.
- **Fixed:** the editor tour's outline sometimes didn't show: it was measured before the editor had laid out, and
  against the window's edge it was cut off. It now finds its target as it appears, follows it, stays inside the
  window, and uses the focus colour, so it reads in the Light theme too.

## 0.1.0 (2026-11-16)

The first preview. It's built for macOS. The Windows version is written but hasn't been tested on a Windows computer
yet.

### Record

- Record a display, a window or an area, with the computer's sound, a microphone and a camera. Recordings are HEVC in
  a fragmented MP4, encoded by the Mac's media engine, so a crash loses at most two seconds.
- Window recordings keep their menus. The window's app is recorded on its display and cropped to the window, so a
  dropdown or sheet over the window shows at full size, and the crop follows the window as it moves. Menus that
  another process draws over the window, such as System Settings' panes, are added as they appear, never a password
  or sign-in sheet.
- Full-screen apps are listed from their own Spaces and recorded with their toolbars. With Stage Manager on, a parked
  window comes back to the stage first, at its own size.
- Screenshots: ⌥⇧4 picks a screen or a window for a full-resolution picture (without the pointer), opens it in the
  editor to frame and mark up, then copies it or saves a PNG. The next screenshot starts with the last one's look.
- ⌥⇧5 starts and stops a recording. While you record, a small pill shows the time, with Stop and a menu to restart
  or discard the recording; the menu-bar icon can stop it too.
- Shotmaxxing's own windows never show in a recording, and clicks on them, the pill or the menu-bar icon aren't
  recorded.

### Edit

- Auto zoom follows clicks, typing, the control in use and what changes on screen, and says why each zoom is there.
  Choose how far it zooms and whether it glides or cuts, or add, move and remove zooms by hand.
- A rendered cursor: size, smoothing, styles, click effects, snapping to clicks, a spotlight, motion blur and click
  sounds.
- The look: wallpapers, padding, corners, a shadow, and 16:9, 4:3, 1:1 or 9:16.
- A timeline to trim, split and change speed, with text, arrows and blur.
- Sound: voice cleanup and silence cutting on the computer, a voice-over recorded in the editor, and music under the
  whole video that fades out at the end.
- Captions transcribed on the computer with Whisper (a one-time 60 MB model download, checked against a pinned hash).
  Every word can be fixed, they come in two styles, they're drawn into exports exactly as previewed, and they save
  as SRT or WebVTT.
- A camera bubble, autosave and version history.
- Export to MP4 (H.264 or HEVC) or GIF with the sound mixed, or any frame as a PNG. Exports wait in a queue and render
  one at a time.

### Agents

- Connect Claude Code, Claude Desktop, Codex, Cursor, VS Code, Windsurf, OpenCode or Gemini CLI from the Agents page,
  in one click. Disconnect takes the entry out again.
- `shotmaxxing mcp`, an MCP server with 15 tools: list sources and devices, record, tidy up, style and export, and
  plan and perform takes.
- Planned takes: the agent writes a take script, and Shotmaxxing performs it at a human pace while it records, with
  curved pointer moves, settled clicks and readable typing. Controls are found through Accessibility and checked
  again just before each click.
- The person allows each agent session and each take on the take card, which names the program that's asking and
  who signed it. The card follows the take live, with Pause, Take over and Stop.
- Takes never type into password fields. Pressing Esc three times or moving the mouse stops one at once. A sign-in
  step hands control to the person until they hand it back (⌥⌘Return), and that wait is cut from the video.
- The `shotmaxxing` command: sources, devices, record, export, info, zoom, take validate, take schema, take prepare,
  take run and open, with `--json`.
- An agent skill that teaches agents the workflow ([skills/shotmaxxing](skills/shotmaxxing/SKILL.md)).

### Stays cool

- Nothing animates or redraws while the app sits idle, and there are no live previews while recording.
- Low power mode turns the work down on battery or when the computer runs warm. The recording itself is never slowed
  down.

### Privacy

- Recordings, projects and captions stay on the computer. There's no telemetry, analytics or account.
- The app goes online for two things: once a day it asks GitHub whether a newer release is out (Settings → Check for
  updates turns that off), and the captions' model downloads once, the first time you make captions.

### Windows

Recording (the screen, windows, the pointer, clicks and shortcuts, the computer's sound, microphones and the camera),
screenshots, export, captions, voice-overs, agent takes (through UI Automation and SendInput) and the control pipe are
all written, build on CI and pass its tests, but haven't been tried on a Windows computer. Expect rough edges.

### Known limitations

- The macOS app isn't notarized and the Windows installer isn't signed yet, so each system warns the first time. The
  [README](README.md#install) says how to open them.
- In a window recording, a menu that reaches past the window's edge is cut at that edge. Record the screen or an area
  to keep it whole.
- Takes use the real pointer and keyboard, so leave the computer alone while one runs. Takes on a virtual display of
  their own are planned.
- There are no automatic updates yet: the app tells you when a new version is out and links to it.
