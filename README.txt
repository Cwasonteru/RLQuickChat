RL QuickChat
============

A small Windows helper for Rocket League chat. It sits in the tray, watches
the game, and sends chat lines for you from key or controller combos, so you
can call a rotation or say nice shot without stopping to type.

It is a personal build, made for my own play. It is not the Custom Quick Chats
product, and it has nothing to do with Psyonix, Epic or Medal. Everything runs
on your PC: no account, no licence key, no installer.

Unzip it anywhere and run RLQuickChat.exe. That is the whole install.


What you need
-------------

Windows, and Rocket League set to Borderless or Windowed if you want the
on-screen overlays. Exclusive fullscreen cannot show them; that is a Windows
rule, not a setting in this app. The .NET Framework that ships with Windows is
enough, there is nothing else to download.

Windows will probably say "Windows protected your PC" the first time, because
the program is not code-signed. More info, then Run anyway. Some antivirus
engines flag it too, since a program that sends keystrokes looks like one to a
scanner. It only sends keystrokes; it never touches the game itself.

Leave it running while you play.


First time
----------

The settings below are the ones that actually matter. They are all in the
window menu, and there is a Setup Wizard in there that walks through them and
finishes with a test send.

1. Controls / Keybinds: set the Public, Team and Party chat keys to whatever
   you have bound in Rocket League (T, Y and U out of the box). The app presses
   those keys for you, so if they do not match, nothing lands in chat.

2. The controller triggers are the D-pad from the start. Keyboard triggers
   begin unbound, so nothing you use in game gets taken away from you.

3. Unbind Rocket League's own quick chats on the D-pad, or the game will send
   its message and this app will send yours, and you get two.

4. Win/loss counting and the player ranks need Rocket League's local Stats API,
   switched on by editing one file. See the section further down. Chat works
   fine without it.


Sending a quick chat
--------------------

Primary. Press a trigger direction, then a second direction. The first one
picks a row of four, the second sends that one. A small preview appears over
the game while you decide and closes by itself after the first-press timeout.

Secondary. Hold RB / R1, or tap whatever you bound to Secondary Menu, before
the two directions, and you get the second set of sixteen.

For presets where the first input picks a category:

    1  or D-Pad Up      Information
    2  or D-Pad Left    Compliments
    3  or D-Pad Right   Reactions
    4  or D-Pad Down    Apologies

Messages in the Extras folder (post-game, pre-game, funny, requests) use the
keyboard numbers 5 to 8.

Folders matter. While the RL chats folder is active, the Extras inputs do
nothing. Switch with Next / Previous / Cycle Folder (Ctrl+Alt+4, Ctrl+Alt+5
and Ctrl+Alt+3 by default), from the tray, or by clicking a folder header in
the list. The status strip always shows the folder you are in.

From the keypress to the message appearing is about 120 ms, and the car keeps
moving the whole time. The app never takes control of the car.


Free chat
---------

Ctrl+Alt+F while the game is focused brings up a small text box over the game.
Type, Enter to send, Esc to cancel, Backspace to delete. The game keeps focus
and does not see any of it until you send.


Overlays
--------

Five separate click-through windows. None of them take focus, and clicks pass
straight through them to the game:

  - Status, showing enabled or not, chat type, folder, language, active preset
  - The chat menu, plus a confirmation of what was sent
  - The win/loss session counter
  - The free chat box
  - Player ranks, shown while you hold your scoreboard key

Options -> Overlay switches each one on or off, sets the scale, and has a
Preview button. More -> Position overlay widgets lets you drag them around on
a still of the game. Positions are saved as a fraction of the window, so they
follow any resolution.

Player ranks read each player's platform ID from the live scoreboard and look
the rank up through a community service, mmr.kmdw.dev. That lookup is the only
thing this app ever sends over the internet, and the answer is cached for
30 minutes per player. If the service cannot be reached you get a dash and
nothing else changes.

If you record with Medal, Options -> Medal picks which of the overlays Medal
should capture. Medal needs Desktop Capture for these; its normal game capture
only records the game window itself.


Win/loss counter
----------------

It counts one session at a time. Hold + and - together to arm it, type +2 for
two wins or -1 for one loss, then Enter. The overlay shows the running net
score.

A session ends when Rocket League closes, when this app closes, or when you
reset the counter. At that point the tally goes into its own file in "Win-Lose
Counter sessions", next to your settings, and the counter starts again at
zero. It keeps counting and saving even with the overlay switched off.

For automatic counting, Rocket League needs its Stats API turned on. Edit
Documents\My Games\Rocket League\TAGame\Config\TAStatsAPI.ini so it contains:

    [TAGame.MatchStatsExporter_TA]
    Port=49123
    PacketSendRate=1

Then restart the game. Only online and LAN matches carry a match id, so
Training, Free Play and Offline are ignored on their own. The app works out
which team is yours from your name in the game's Launch.log.

Quick chat triggers are also gated on a live match by default, so they do
nothing in the main menu, Training, Free Play or Offline, and the status strip
reads NOT IN MATCH. Options -> Quick Chat has a switch to allow them in Free
Play if you want to practise.


Auto-send
---------

Rules that say something for you when a match event happens: match start, match
end, win, loss, a goal, a save, a demolition, for your side or the other one.
Each rule holds several lines and one is picked at random so it does not repeat
itself. Only one rule fires per event, and a goal that gets replayed does not
send again at the kickoff.

The lines can contain player names. [Tm8_Name] and [Opp_Name] become one live
name, [Tm8_Names] and [Opp_Names] list everyone on that side, [Everyone] is the
rest of the lobby, and [Attacker] and [Receiver] are the two players in the play
that just happened. Typing a square bracket in any message box pops up the list.


Other things in there
---------------------

A launch dropdown: normal, offline, with BakkesMod, or open RLBotGUI. Import,
export and print for presets. Automatic backups you can browse and restore.
Item shop alerts. Dark or light theme, seven colours, a background picture or
model, and music. Start with Windows, or open by itself when Rocket League
starts. Chimes for each action, if you like that sort of thing.


If something is off
-------------------

Chat arrives missing its first letter or two.
    The game had not opened its chat box yet. Options -> Quick Chat, raise
    Chat-open wait by 10 or 20 ms, or switch to the Reliable speed preset.
    Automatic messages already wait 60 ms longer than the rest, because they
    fire during the busiest moments of a match.

Nothing is sent at all.
    Check the three chat keys match Rocket League, and that the game window is
    focused. The app will not type into anything else.

The overlays are invisible.
    Rocket League has to be Borderless or Windowed.

Win/loss never counts.
    Do the Stats API block above, then restart Rocket League. If it still does
    nothing, read the log line in the main window: it says whether it could
    find your name in Launch.log. Manual + and - always works regardless.

A second copy will not open.
    That is deliberate, so it cannot steal focus from a match you are already
    in.

Antivirus complains, or the hotkeys stop working.
    If you run Rocket League as administrator, run this the same way. Windows
    blocks keystrokes from a normal program into an elevated window.


Your files, and removing it
---------------------------

Everything is saved in a folder called config next to the exe, or in
%APPDATA%\RLQuickChat\config if that folder is read-only. Inside it:

    settings.json                 your settings
    presets.json                  your presets and folders
    autosend.json                 automatic chat rules
    backups\                      timestamped snapshots
    Win-Lose Counter sessions\    one file per session

Settings are saved as you change them, and every save also takes a backup
snapshot, throttled so the folder does not fill up.

To remove the app, delete the exe and the config folder. There is no installer,
no service, and nothing written anywhere else. If you turned on start with
Windows, switch that off in Options -> Advanced first.


What it does and does not do
----------------------------

It never opens, reads or writes the Rocket League process, never edits game
files, and never touches game memory. It sends ordinary keyboard input the way
a real keyboard or an on-screen keyboard does, and it reads the window title
and class so it knows which window is the game. The keyboard hook it installs
exists only to notice the combos you have bound.

Spanish mode translates locally, on your machine, using an Ollama model if you
have one running at 127.0.0.1:11434, and falling back to a built-in phrase list
if not. Nothing is uploaded. The player rank lookup described above is the only
outbound traffic the app makes.

The built-in background model is CC BY 4.0 by False_idol. Rocket League and its
logo belong to Psyonix. This app is not affiliated with Psyonix, Epic, Medal,
or with the original Custom Quick Chats.
