Splitter @VERSION@ for Windows - sixteen free virtual cables
============================================================

Splitter adds sixteen virtual cables to Windows. Whatever an app plays
into one end of a cable, another app can record from the other end. Any
app can use them; BananaSplit is not needed. The cables are named after
BananaSplit's channels, one for each.

The eight input strips. The cable of strip N (1 to 8) is:

  "Splitter N"          a playback device. Choose it as an app's output
                        (Discord, a browser, OBS, a game) to send that app
                        to BananaSplit.
  "Splitter N Output"   a recording device. BananaSplit's input strip N
                        records it, so whatever plays into "Splitter N"
                        arrives on strip N.

The eight buses (A1 to A5, B1 to B3; BananaSplit calls A1 to A5 V1 to V5).
The cable of bus B1, say, is:

  "Splitter B1"         a recording device. Choose it as an app's
                        microphone (Discord, OBS, a call) and the app hears
                        bus B1's mix.
  "Splitter B1 Input"   a playback device. BananaSplit's bus B1 plays into
                        it.

In BananaSplit, each channel's menu switches its cable on or off. The
strips and B1 to B3 have theirs on to begin with; A1 to A5 have theirs off.
Strips 7, 8 and buses V4, V5, B3 are used only once you add them with
the + buttons (BananaSplit 2.9.34 and later).

All cables run at 48 kHz stereo. The sample format (16-bit, 24-bit or
32-bit float) can be set per device under Sound settings > device >
Properties > Advanced. Each cable adds about 30 ms of delay.


Install
-------
Double-click install.cmd and allow it to make changes. It installs the
driver and creates the sixteen cables. Running it again updates the driver.

If Splitter 0.1.0 is installed, double-click uninstall.cmd first (and
restart if it asks), then install.cmd. install.cmd checks for this.

From a terminal or a script: install.cmd and uninstall.cmd return the exit
code of the script (0 = done), also when they had to open an administrator
window first. Set SPLITTER_NOPAUSE=1 to skip the "press any key" at the end.

Splitter runs on x64 PCs only, not on PCs with an ARM processor.

THIS IS A TEST BUILD unless this folder has no splitter-test.cer file. A
test build is signed with a test certificate, not by Microsoft, and Windows
only loads it in test-signing mode:

  1. In an administrator Command Prompt:  bcdedit /set testsigning on
     (Secure Boot must be off for this; some games' anti-cheat refuse to
     run in test mode.)
  2. Restart the PC.
  3. Run install.cmd.

To leave test mode later: bcdedit /set testsigning off, and restart.


Remove
------
Double-click uninstall.cmd. It removes the cables, the driver and the
test certificate that install.cmd made this PC trust.


Licence
-------
MIT (LICENSE.txt). Parts of the driver come from Microsoft's
SimpleAudioSample (Windows-driver-samples) under the Microsoft Public
License (LICENSE-MS-PL.txt).

The source code is at https://github.com/LudaLunizz/Splitter
