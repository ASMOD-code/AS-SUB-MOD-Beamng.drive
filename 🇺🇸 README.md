AS MOD: COMPLETE GUIDE
==========================

Installing the mod, app windows, visual subwoofer, and "Bridge"
(audio from Yandex Music and other programs in your car).

TABLE OF CONTENTS
----------
1. What you need
2. Installing the mod
3. How to add the GUI (mod apps)
4. Visual subwoofer
5. "Bridge": audio from other apps
6. Troubleshooting
7. Uninstalling

1. WHAT YOU NEED
------------
- BeamNG.drive for Windows.
- The AS_MOD.zip mod file.
- For "Bridge," additionally: the AsmodBridge.exe file and Windows 10 version 2004
  or later.

The mod consists of two parts that work together:

- AS_MOD.zip: the mod itself. Install it in the game like any other mod.
- AsmodBridge.exe: a small helper program for "Bridge." Do not install it in the game;
  run it separately, like a regular Windows program.

2. INSTALLING THE MOD
-----------------
1. Download AS_MOD.zip and DO NOT EXTRACT IT.

2. Put the archive in the game's mods folder. The game's user folder is usually located
   here:
     - %LOCALAPPDATA%\BeamNG\BeamNG.drive\current\mods
       (newer game versions)
     - Documents\BeamNG.drive\mods
       (older game versions)

Quick way to open the right location: press Win+R, paste
   %LOCALAPPDATA%\BeamNG, and press Enter. If the mods folder doesn't exist, create it.
   The game launcher also has a button for managing the user folder
   (menu item names vary depending on the version).

3. Launch the game. The mod will load automatically. You can check this in the list
   of installed mods.

4. If you're updating the mod, just replace the old AS_MOD.zip with the new one and
   restart the game.

Music
~~~~~~
Put music for the built-in player in the settings\AS MOD folder inside the game's
user folder, for example:
  %LOCALAPPDATA%\BeamNG\BeamNG.drive\current\settings\AS MOD

The mod creates this folder itself during its first scan, but you can also create it manually.

- Format: mp3.
- Filenames in the format "Artist - Title.mp3" are parsed automatically: both the artist
  and title will appear in the player.
- The old settings\autozvuk folder is also read.
- If you add files while the game is running, refresh the list in the app
  (rescan button) or reload the map.

3. HOW TO ADD THE GUI (MOD APPS)
-------------------------------------
The mod has two windows: "AS MOD: Phone" and "AS MOD Stereo."

1. Load any map and get in a car.

2. Open the menu (Esc) and go to the UI Apps section (interface apps). Depending on
   the game version, it may be named slightly differently; look for the option to add apps.

3. Click Add App and select "AS MOD: Phone" and/or
   "AS MOD Stereo" from the list.

4. Drag the window wherever you like and resize it if you want.
   Default sizes: phone 326x650, stereo 566x280.

5. Save the layout and close the menu.

If the apps aren't in the list, check that the mod is enabled and restart
 the entire game.

What's inside
~~~~~~~~~~
PHONE (lock screen, home screen, and apps):
- Yandex Music-style player: "My Wave," search, favorites,
  shuffle, and repeat;
- AS MOD app ("Sound" screen): bass, shaking, speaker cones, subwoofer position,
  3D exterior sound, bass-shattered windows, winter theme;
- "Bridge" app (see section 5).

STEREO: bass level control, track controls. The MOD button
switches the source between USB (your mp3s) and Bridge.

4. VISUAL SUBWOOFER
----------------------
The 2x12 subwoofer (two 12-inch speakers, about 27 kg) bolts to the body
like a car part. It rotates, shakes, and deforms along with the car, while the
speaker cones move in time with the bass.

Setup (once for each car)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
1. Spawn the car you want to install the subwoofer in.

2. Wait a few seconds. The mod will prepare the mount automatically and show
   this message: "Subwoofer mount prepared for this car.
   Reload the car."

3. SELECT THE CAR AGAIN (spawn it one more time) so the game loads
   the new part.

4. Open PARTS -> LICENSE PLATE DESIGN -> AS MOD Subwoofer
   2x12: ...

5. Choose which way the speakers face: backward, forward, up, left, or right.

If the message doesn't appear, open the AS MOD app on your phone, go to the
"Sound" screen, and tap the "Prepare subwoofer for car" button.

Position and settings
~~~~~~~~~~~~~~~~~~~~~
Everything is done on your phone: AS MOD app, "Sound" screen. Changes take effect
immediately, without reloading the car.

- Subwoofer: right - left, forward - backward, down - up: fine-tune
  the position in centimeters.
- Reset position: returns everything to zero.
- Bass: overall bass level.
- Shaking: how much the car parts rattle.
- 2x12 cones: speaker movement. They work even when shaking
  is turned off.

The position is remembered between game launches.

If something isn't right
~~~~~~~~~~~~~~~~~~
- The "AS MOD Subwoofer" part isn't in the list. This car probably doesn't have a
  "License Plate Design" slot, so you can't install the subwoofer on it.
- The setup message didn't appear. Press "Prepare subwoofer for
  car" (see above).
- The car behaves strangely after installing the part. Choose a different
  speaker direction or adjust the position with the sliders. If that
  doesn't help, remove the part and tell the mod author the car's name.

5. "BRIDGE": SOUND FROM OTHER APPLICATIONS
------------------------------------
"Bridge" takes audio from the selected program (Yandex Music, a browser, etc.) and
plays it through the car. The sound passes through the same effects as your MP3s: bass,
vibration, subwoofer diffusers, interior/exterior, 3D.

The game's built-in browser can't capture audio from other programs on its own,
so a small helper program, AsmodBridge.exe, is required. It takes audio from
THE SELECTED APPLICATION ONLY (the game's own audio isn't captured, so there's no
feedback loop) and sends it to the mod. Everything happens on your computer
(address 127.0.0.1); nothing is sent over the internet.

Installing and launching the helper
~~~~~~~~~~~~~~~~~~~~~~~~~~~~
1. Put AsmodBridge.exe in any convenient folder (not the mods folder).
   No installation is needed.

2. If Windows Defender or another antivirus flags the unknown file
   (the program isn't signed), add it to the exceptions. The source code is
   alongside it (AsmodBridge.cs) and can be inspected.

3. Double-click AsmodBridge.exe to launch it. A black window will open. DO NOT
   CLOSE IT while listening to music in the game. Administrator privileges aren't needed.

4. Check: open http://127.0.0.1:47921/ in your browser. The message
   "ASMOD Bridge is working" should appear.

To have the helper start with Windows: press Win+R, enter
shell:startup, and put a shortcut to AsmodBridge.exe there.

Connecting in the game
~~~~~~~~~~~~~~~~~~
1. Start playing music in the desired application (Yandex Music, a browser, etc.).

2. In the game, open the phone -> the "Bridge" icon -> the "Check connection" button.
   Connecting may take a few seconds: the mod automatically cycles through the available
   connection methods.

3. Once connected, a list of applications will appear on the screen. Applications currently
   playing audio are marked with a green dot.

4. TO TEST, first select "Test tone": you should hear a hum, and the car
   should vibrate. This means the connection between the game and the helper is working.

5. Select the desired application: its audio will play through the car. Tapping it again
   stops the bridge.

6. You can also stop it by tapping "Disconnect bridge" or selecting any track
   in the player.

On the stereo, the MOD button turns on the bridge immediately: it selects the last
used application or the first one currently playing. Pressing it again switches
the source back to USB.

Muting the original audio (to prevent echo)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
The helper takes a copy of the audio, while the application itself continues playing through the speakers.
So without taking additional steps, you'll hear the music twice: from the speakers and from
the game, with the game audio slightly delayed. The "Bridge" screen has a
"Mute original" toggle, which is on by default.

How it works: the helper turns the selected application's volume down in the
Windows mixer almost to zero and boosts the audio sent to the game by the same
amount. The volume in the game remains unchanged. When the bridge is stopped or
the helper is closed, the application's volume is restored.

IMPORTANT. This mode is new, and it has only been tested on a real Windows system by the mod's
author, not its developer. If you can still hear the original audio, turn off
the toggle and use the manual method below.

MANUAL METHOD (tested and working):
1. Open Settings -> System -> Sound.
2. Scroll down to "App volume and device preferences"
   (on Russian Windows 10/11) and open it.
3. Find the desired application (Yandex Music, browser) and in the "Output" column
   select another device that you can't hear from. For example, a monitor without speakers connected via HDMI/DisplayPort or disconnected
   headphones will work.
4. Leave BeamNG set to your regular speakers or headphones.

Windows will remember this selection, so you only need to configure it once.

Don't manually turn down the application's volume in the Windows mixer: the audio copy
is captured after the application volume control, so it will also be quiet in the game.

Details
~~~~~~~~~~~
- Audio delay in the game is about a quarter of a second (audio is sent in chunks through Lua
  ). Bass and vibration aren't affected.
- For a browser, audio from ALL its tabs is captured at once.
- The helper must be running before you use the bridge (or be added to
  startup).
- The helper remembers the last selected application and the state of the
  "Mute original" toggle.

6. TROUBLESHOOTING
------------------
"No helper" or "The game couldn't connect to the helper":
- Check that the AsmodBridge.exe window is open and didn't close with an error.
- Open http://127.0.0.1:47921/ in your browser: the message "ASMOD
  Bridge is working" should appear. If it doesn't, port 47921 may be in use or the program
  may be blocked by antivirus software.
- When the mod connects, the helper window displays the line "Mod
  connected" (using one of three methods). If it doesn't, tap "Check
  connection" again and wait a few seconds.
- The "Details" field on the phone lists the reason for each connection
  method; it's useful to show this to the mod author.

My application isn't in the list:
The list includes programs that have already played audio. Start playing
music and wait a couple of seconds: the list updates automatically.

I hear an echo (the audio plays twice):
Turn on "Mute original" or use the manual method from
section 5.

The application stayed quiet after the helper closed unexpectedly:
Open the Windows volume mixer and restore the application's volume. The helper
also saves the previous volume to a file and restores it the next
time it starts, when the application is running again.

There's no sound at all:
Make sure the selected application is actually playing audio and the phone shows the status "Audio playing". The status "No signal" means the bridge
is connected, but there's no audio input.

Windows says it can't capture the application's audio:
Capturing audio from an individual application requires Windows 10 version 2004 or
later.

7. UNINSTALLATION
-----------
1. Close the helper (the AsmodBridge.exe window) and delete the file.
2. Delete AS_MOD.zip from the mods folder.
3. If desired, delete the settings\AS MOD folder (it contains your tracks and subwoofer position) and %APPDATA%\AsmodBridge (the helper's settings).
4. Subwoofer: remove the part from the car before uninstalling the mod; otherwise, the car may fail to load without the mod.
