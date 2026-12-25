# User guide

Trailer TV plays Steam store trailers when your Deck or PC sits idle in Game Mode, like the old SteamOS screensaver did. This page covers what's on screen, the buttons, and every setting. Screenshots are from a Steam Deck.

## Getting started

1. Install [Decky Loader](https://decky.xyz) if you don't have it.
2. Download the latest Trailer TV zip from the [releases page](https://github.com/mdeguzis/decky-trailer-tv/releases) and install it from Decky's settings (Developer > Install plugin from zip). After that the built-in updater keeps it current.
3. Open the Quick Access Menu (the `...` button), pick Trailer TV, and make sure it's enabled.
4. Leave the Deck alone. Trailers start after the idle time you picked, or Steam's own dim timeout if you left it at 0.

The QAM panel has the everyday options: on/off, where trailers come from, audio and the idle time. Everything else is on the Settings page (Trailer TV in the QAM, then Settings), split into General, Player, Controls, Content and Skipped Games in the sidebar.

## What's on screen

![A trailer playing, with the game title, a library icon, platform icons and the review rating in the bottom left corner](images/1-playing.png)

While a trailer plays, the bottom left corner tells you what you're watching:

- The game's title. Long names wrap onto a second line.
- An icon before the title if the game is yours. The blue square with three bars means it's in your library, a white bookmark means it's on your wishlist, and anything else gets no icon.
- Under the title, the systems the game runs on natively, the way the Steam store shows them: Windows, Apple for macOS, and the Steam logo for SteamOS + Linux. A game that only runs on the Deck through Proton shows Windows alone.
- Steam's overall review rating, like Very Positive (82%).

DLC trailers play too. They carry a small green DLC tag between the platform icons and the rating, so an expansion isn't mistaken for the game itself.

![A DLC trailer: The Binding of Isaac: Afterbirth, with the bookmark for a wishlisted game and the green DLC tag next to the rating](images/7-dlc.png)

All of these hide while the player controls are up and come back when they go away. Settings > Player > Info text size makes the title and the line under it bigger or smaller together.

## Player controls

![The control bar along the bottom: previous, pause, next, time code, progress bar, volume, Store and library buttons](images/2-controls.png)

Press A or any direction on the D-pad to bring up the controls. They sit in a thin bar along the bottom, like Steam's own video player, and hide again after a few seconds.

- Left and right on the D-pad move along the bar.
- Previous, pause and next do what they say. The progress bar shows how far into the trailer you are, and you can tap it to jump.
- Store opens the game's store page on top of the screensaver. Press B on the store page and you're back on the same trailer where you left off.
- The stop sign never plays that game again: it's dropped from the playlist and the next trailer starts. On a DLC trailer it stops all DLC for that game instead, while the game's own trailers keep playing. Settings > Skipped Games lists everything you've skipped (DLC ones as "DLC for" the game), and Remove puts one back.
- The button at the right end adds the game to your wishlist (a bookmark), or for a game you already own, opens its page in your library (three bars).

### Volume

![The volume slider above the bar, with a speaker icon at the top meaning system volume](images/3-volume.png)

Up and down on the D-pad change the volume and show a small slider, without bringing up the whole bar. The icon at the top of the slider says which volume you're changing: a film strip for the trailer's own volume, or a speaker for Steam's system volume (see Volume controls system volume below). Clicking the right stick (R3) or pressing the speaker button mutes and unmutes. The Deck's own volume buttons work too and show the same slider with the system level, because Steam's usual volume display is hidden behind the player.

Audio is off until you turn it on in the QAM. A screensaver that starts blaring in a quiet room isn't much fun.

### Closing the screensaver

![The "Press B again to exit" prompt in the top right corner](images/6-exit-prompt.png)

Press B twice. The first press puts the controls away if they're up and shows "Press B again to exit" in the top right. Press B again within three seconds and the screensaver closes. If you wait, the prompt goes away and nothing happens, so a stray bump of the B button won't end it.

X, Y, Menu and Escape on a keyboard close it with one press, unless you've given that button a hotkey.

If your Deck has a Security PIN (Steam Settings > Security), closing Trailer TV locks the Deck and asks for the PIN first, the same as waking from sleep.

## Button shortcuts

![The Controls tab of the Settings page: player controls, then Button shortcuts with every hotkey listed](images/4-settings.png)

Turn on Settings > Controls > Button shortcuts to control the player without bringing up the bar. These are the defaults:

| Button | Does |
|---|---|
| L1 / R1 | Previous / next trailer |
| L2 / R2 | Back / forward 10 seconds |
| X | Pause or play |
| Y | Put the game on your wishlist, or take it off if it's already there. A note in the bottom right corner says which |
| R3 (click right stick) | Mute or unmute (works even with shortcuts off) |

Most presses flash a small icon in the top right corner. Pause, seek and mute also bring up the bar for a moment so you can see the time code, and a pause keeps it up for five seconds. Skipping with L1 or R1 doesn't, because Steam's screenshot shortcut uses the same buttons and a screenshot shouldn't catch the bar.

### Customize hotkeys

![The Player hotkeys screen: each action with its button and a Clear button (this one has Next trailer moved to the right trackpad)](images/5-hotkeys.png)

Settings > Controls > Customize hotkeys lists every action with the button it's on. Select an action, then press the button you want for it. Clear switches that action off, and Reset to defaults puts everything back. A button can only do one thing, so pressing one that's already taken moves it to the new action.

Any button that reaches the player can be bound, so what's available depends on your controller. On a Steam Deck that's the shoulder buttons, triggers, X, Y, the stick clicks, a trackpad click, View, Menu, and the back grips if your Steam Input layout sends them as buttons. A, B and the D-pad stay the player's own.

## Settings reference

The Controls and Player tabs of the Settings page:

| Setting | Default | What it does |
|---|---|---|
| Button shortcuts | Off | The hotkeys above |
| Customize hotkeys | | Change which button does what |
| Volume controls system volume | Off | D-pad up and down change Steam's system volume instead of the trailer's. The slider follows the Deck's volume buttons too |
| Mute navigation sounds | Off | Silences Steam's menu sounds while the screensaver plays. They come back when it closes, and your Steam UI sounds setting isn't touched |
| Show store link | Off | The Store and wishlist / library buttons on the bar |
| Show library and wishlist icon | On | The icon before the title |
| Show review rating | On | The rating under the title |
| Show platforms | On | The Windows, macOS and SteamOS + Linux icons |
| Show up next | Off | The next game's name, just above the bar |
| Info text size | Medium | Size of the title, rating and up next text. Bigger text moves the title up to make room |

### Where trailers come from

Pick a source in the QAM or on the Settings page's Content tab:

- Latest, Popular, Trending or Random: from the Steam store.
- Tags: games with any of up to 10 Steam tags you choose.
- For you: games on your wishlist, plus games you own and have played for less than an hour.
- Wishlist: just your wishlist.
- Most wishlisted: Steam's most wishlisted upcoming games.
- The Game Awards: every game on this year's Game Awards page on Steam (nominees, winners and the trailers shown at the show).
- Steam sales: the sales Steam is featuring on its front page, moving on to the next one each time the playlist is built.
- DLC: expansions and other DLC you don't have yet, for games you own. Steam's store is looked up a few dozen games at a time and the answers are kept for a week, so with a big library the list grows over the first few builds.

### Content controls

Settings > Content uses the same content warnings as your Steam store preferences, and copies them the first time Trailer TV runs. Family-friendly hides everything with a warning, skips games rated ESRB M or AO and PEGI 16 or 18, and only plays trailers Steam marks as suitable for all ages.

Skip games I already own (off by default) leaves out trailers for games already in your library. With the For you source, that leaves just your wishlist. DLC counts on its own: an expansion you don't have yet still plays even when you own the game, and DLC trailers show a small green DLC tag next to the rating. Only DLC for games I own (on by default) skips DLC for games you don't have, whatever the source. DLC for games I've played first (on by default) has the DLC source start with the games you've spent the most time in, so their DLC turns up first.

## Playlist, history and skipped games

The Settings page has three lists, each with a search box at the top (case and accents don't matter, and every word you type has to match):

- Trailer Playlist: what's queued up, with a Store button for each game. Refresh builds a new one.
- Trailer History: the trailers you've watched, newest first. It keeps the last 200 and survives restarts.
- Skipped Games: everything you've stopped with the stop sign. Remove puts a game back.

## Troubleshooting

- Nothing plays: check Trailer TV is enabled in the QAM. Trailer TV turns Steam's own screensaver off while it's on and puts it back when you turn Trailer TV off. If you switched Steam's back on by hand, turn it off again (Settings > Power > Start screensaver after: Disabled, for both battery and plugged in), since the two share an idle timer and Steam's wins.
- "Waiting for the network..." or "Couldn't load trailers yet": the playlist build failed, usually because the network wasn't up yet after a reboot. Trailer TV keeps retrying on its own and starts playing as soon as trailers arrive. The line at the bottom shows whether it can reach Steam.
- The Deck's screen still dims while trailers play: that's the Deck's compositor dimming the panel on its own timer, and plugins can't stop it. On a TV it doesn't matter, since the TV drives the picture.
- Something else is off: Settings > Logs shows what the plugin did, and the debug overlay (Settings > General > Debug) shows the playback state on screen, including the last controller button the player saw, which helps when a button doesn't seem to do anything. Include the log when you [open an issue](https://github.com/mdeguzis/decky-trailer-tv/issues).
