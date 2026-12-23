# BBar and BManager

Two apps for Windows 11 that work well together:

- **BBar** replaces the taskbar.
- **BManager** replaces Task Manager and File Explorer, in one window. It opens pictures, videos and PDFs too, and notes (**BNotes**) come with it.

**[Download the setup file](../../releases/latest)**, open it and press Install.

![The bar](pictures/bar.png)

![Two folders side by side in BManager](pictures/files.png)

![What's running, with its history](pictures/apps.png)

*The apps and files in these pictures are made up.*

## What they do

**BBar**
- Every open window as a small live picture, with a large preview when you point at it
- Window layouts: one app above, one below, or your own arrangement. Dragged out, a window gets its old size back
- Edited on the bar itself: drag things where you want them, click to hide
- What you copied in the last week, emoticons and symbols, screenshots of a piece of the screen
- Desktop icons that open with one click
- Pause a program from the bar, and open the window you closed last again
- After a restart, one click opens everything that was open before
- Processor, memory, network and battery, and a cup that keeps the laptop awake

**BManager**
- Everything running, grouped by app, with a history. "Why is it slow?" answers in plain words
- Files in tabs or side by side, single-key shortcuts, folder sizes by themselves
- Folders open inside the list, and zips open like folders
- Files and folders locked with a password (AES-256), used like any folder. 7-Zip opens them too
- Copies that go on by themselves after a pulled stick, a lost connection or a restart
- PDFs: read them, find and copy words, follow links; join, split and sort pages, mark words, write on them, sign
- Pictures, PDFs and videos made just small enough to send
- Programs that start with Windows can wait until the laptop is calm
- A right-click menu with everything Windows offers, which you can put together yourself
- Any file on every disk while you type, also in the Win menu. The list of names stays on your PC
- Search in folders and inside text, Word, Excel, PowerPoint and PDF files
- Finds duplicates, big old files, what deleted apps left behind and what grew since last week
- Makes games and other big folders take up to half the room, where they are; they open as before. Or moves them to another disk, and programs still find them at the old place
- Uninstalls and updates apps; cuts and shrinks videos, using every graphics chip at once

English, Polish, Russian and Chinese (Simplified). 14 colour themes, and an editor for your own.

<img src="pictures/layouts.png" width="400" alt="Window layouts"> <img src="pictures/signs.png" width="370" alt="Emoticons and symbols">

## Good to know

- Needs 64-bit Windows 11. No administrator rights, and nothing else has to be installed.
- **Early, home-made version**, used so far on one laptop. Expect a bug or two, and please [say what went wrong](../../issues).
- Windows may say "Windows protected your PC", because the apps aren't signed. If you trust them: More info > Run anyway.
- The Windows taskbar is hidden while BBar runs and comes back when you exit it: right-click an empty part of the bar > Exit BBar.
- BBar listens to the keyboard for its shortcuts. Exit it before games with strict anti-cheat.
- Everything stays on your computer; the apps send nothing about you anywhere. Once a day they ask GitHub for the newest version's number, which you can switch off. Otherwise the web is used only when you search it, and Windows' own winget looks for app updates after you agree.
- To remove it: Windows' Settings > Apps > Installed apps > BBar and BManager.

## Already have it?

From 0.9.1 on, the apps tell you about a new version by themselves: press Update. From 0.9.0, download the small file "Update BBar and BManager" from the [latest version](../../releases/latest) once, open it and press Update.

## Licence

Free to download and use. The code isn't published, and all rights are reserved: please don't sell the apps or pass them on as your own. They include FFmpeg (LGPL 2.1), ManagedShell (Apache 2.0) and .NET; their licences come with the setup file and are listed [here](licences).
