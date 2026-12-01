# Getting started

This page gets Storyliner onto your PC and walks you round its window. It also covers the three things that keep your work safe: saving, autosaves and undo.

![The Storyliner window with The celebration open: 1 the left panel, 2 the tabs and the canvas, 3 the details panel, 4 the bottom panel, 5 the canvas toolbar, 6 the status bar](images/getting-started-window.png)

## Install Storyliner

1. Download the installer from this link. It always gives you the newest version: https://github.com/Tvejzer/Storyliner-releases/releases/latest/download/Storyliner-Setup.exe
2. Run *Storyliner-Setup.exe*.
3. It asks who it's for — *Only for me* or *Anyone who uses this computer (all users)* — and which folder to install it in. Keep what it suggests, or choose, and finish.
4. Start Storyliner from the desktop shortcut or the Start menu. From now on, double-clicking a *.quest* file in Explorer opens it in Storyliner too.

**On Linux**, download *Storyliner.AppImage* instead — this link, too, always gives the newest: https://github.com/Tvejzer/Storyliner-releases/releases/latest/download/Storyliner.AppImage — then allow it to run as a program (in its *Properties*, or with `chmod +x`) and open it. Nothing is installed: the AppImage is the whole app.

## Update Storyliner

Storyliner never updates by itself. When it starts, it looks to see whether a newer version is out, and downloads nothing.

![The status bar's Update to … button, naming the newer version, outlined](images/getting-started-update.png)

1. If there is a newer version, the right end of the status bar shows a button, for example *Update to 0.4.7*.
2. Click it when it suits you. The button says *Downloading 0.4.7…* with how far it has got, then *Installing 0.4.7…*.
3. If you have unsaved changes, Storyliner asks about them, as it does when you close it. *Cancel* stops the update, and the button stays.
4. The new version installs over the old one and starts again on the projects you had open.

On Linux the AppImage updates itself the same way: the new version takes the place of the AppImage you started, under the same name and in the same folder, so a start-menu entry or shortcut you made for it opens the new version. If Storyliner can't change that folder, it says so: download the newer AppImage yourself and put it in place of the old one.

To look again by hand, use *Help ▸ Check for updates*. It offers *Update to …* or *Later*, or tells you that you have the newest version. *Help ▸ About Storyliner* says which version you have and what changed in it. *Help ▸ Guide* opens this guide.

## Open the example project

Storyliner comes with a small example project that shows every feature — storylines, dialogue, locations and their situation lists, phases, the journal, templates, voice-over timings — ready to look round and change.

![The welcome screen: Open the example project, outlined](images/getting-started-example.png)

1. On the welcome screen, click **Open the example project**. Or choose *Help ▸ Open the example project* at any time.
2. The first time, Storyliner asks where to put your own copy: *Documents* is suggested. Pick a folder and click **Copy it here**. It's copied there, in a folder called *Storyliner example*, and opens.
3. Next time, the same command opens that copy, with your changes. If you've deleted or moved it, Storyliner asks for a folder again and makes a fresh copy.

The copy inside Storyliner's own folder is never changed. In the browser version, the example opens read-only: look, search and play it, but it can't be changed there.

## Open a test project

Three of your quests are ready to try things in: *Rebellion in Tallon*, *Kill the Dragon* and *The Fallen Leaves*. They're in the *Projects* folder of your copy of the Storyliner folder. *The Fallen Leaves (imported)*, beside them, is the same chapter brought in by the import kit: see [Importing](importing.md).

1. Choose *File ▸ Open… (Ctrl+O)*.
2. Go into *Projects*, then into a quest's folder, for example *Rebellion in Tallon*.
3. Pick its *.quest* file. The project opens on its first [storyline](glossary.md#s) — one quest, or one thread of the story.

Test projects are rebuilt whenever the file format changes, so what you change in them doesn't last. Try anything you like.

To start your own project, choose *File ▸ New project…*, pick an empty folder and give the project a name. A new project starts with one storyline you can play straight away.

## A tour of the window

The numbers match the picture at the top of this page.

1. **The left panel.** Its top half has *Project* — every storyline and what's placed in it — and *Library* — the characters, locations and other things of the world. Its bottom half has *Situations* — every [situation](glossary.md#s), one situation of the story, in the project — and *Facts* — what the game remembers. Click something to open it. *Ctrl+click* opens it in a new tab.
2. **The tabs and the canvas.** Each storyline, situation, dialogue, character sheet or list you open shows in a tab. *Templates*, *Journal* and *Interface text* from the *Project* menu, and every page in the *Tools* menu — *Coverage grid* and the rest — open in a tab of their own, at the right end of the tabs; choose one again and its tab comes forward. Each tab comes back as you left it: a canvas where you were looking, a page as far as you'd scrolled it. When more tabs are open than fit, the one you're on stays in sight: roll the mouse wheel over the tabs to slide them — an end fades where more tabs lie beyond it. The **+** at the far left opens the project map, every storyline at once: see [The project and the project map](project-and-map.md). Under the tabs, the breadcrumb — the path from the project down, such as *Rebellion in Tallon › The celebration* — shows where you are; click a step in it to go back up to it. Each tab of a canvas and each step of the path starts with the tree's letter — **M** the project map, **Q** a storyline, **S** a situation, **D** a dialogue — so two of one name, such as the project map and a quest named like the project, are told apart; point at a letter for what it means. A name too long for its tab or its row shows whole when you point at it. The ← and → buttons at its left go back and forward, like a browser's — so do *Alt+←* and *Alt+→*. The canvas below is where you build the story out of [nodes](glossary.md#n) joined by arrows: see [Canvases, nodes and wires](canvases.md). Every canvas opens at 100%, the size you read and write at; the figure at its bottom left, between **+** and **−**, says how big it's drawn, and a click on it brings back 100%. To write a talk, type a line's words and press *Ctrl+Enter*: the next line starts, said by the other one in the talk — see [Writing dialogue](dialogue.md).
3. **The details panel.** It shows and edits whatever you've selected: a node, an arrow, a placed situation, a row on a page, or the canvas you're in when nothing is selected. *Show ID* at its foot shows the permanent [ID](glossary.md#i) of what's selected, for when you need to copy it.
4. **The bottom panel.** It stays a thin strip until you click one of its tabs: *Search*, *Problems* or *Used by*. Then it springs up. The **▾** at its right end folds it again.
5. **The canvas toolbar.** Buttons and groups to add the nodes this canvas can hold, *Comments ▾*, *▶ Play*, and how many problems the project has. A button that makes one kind of node is named as that node — *Situation*, *Link*, and inside a dialogue *Line* and *Choice*; a group with ▾ lists a few to pick from — *Dialogue ▾*, second, the dialogue nodes, *Logic ▾* Condition, Execution and the phase nodes, *Journal ▾* Quest and Journal, *Location ▾* and *Engine ▾* theirs. What the canvas can't hold is greyed, its tooltip saying where it goes. Each is outlined in the colour of the nodes it makes. See [Canvases, nodes and wires](canvases.md).
6. **The status bar.** Whether you have unsaved changes — and, while you do, when a safety copy of them was last kept — or when you last saved, the number of problems, the project's language, and what *Undo* would take back.

Above it all is the menu bar: *File*, *Edit*, *View*, *Insert*, *Project*, *Tools*, *Play* and *Help*. Click a name to open its menu; while one is open, point at another name to open that one. A list beside a menu item (▸) stays open while you move the mouse to it, even on a slant. Menus answer the keyboard too: *↑* and *↓* walk a menu, *→* opens the list beside an item, *Enter* picks and *Escape* closes.

Point at any button, menu item or field and wait a moment: a tooltip says what it does, and its shortcut if it has one. A tooltip comes only from pointing: when a menu or a dialog closes under a resting mouse, none pops up until you move it.

You can move the panels. Drag a panel by its title (*Project panel*, *Details panel*, *Bottom panel*) to the left, right or bottom edge to dock it there, or drag its edge to resize it. Click **▁** at the right of the left panel's or the details panel's title to fold it to a strip; click the strip to open it again. *View ▸ Layout* shows or hides each panel and saves layouts by name.

## Save your work

Storyliner never saves by itself. Your project changes on disk only when you save.

1. Choose *File ▸ Save*, or press *Ctrl+S*.
2. The status bar changes from *● Unsaved changes* to *Saved* and the time.

The window's title says *● unsaved changes* too. If you close Storyliner, or open another project, with changes not saved, it asks first: *Don't save*, *Cancel* or *Save*. The keyboard is on *Save*, on the right, so *Enter* saves; *Escape* cancels. If you undo back to exactly what you saved, it counts as saved again.

## Autosaves and recovery

Autosaves are a safety net. They are never your project.

- Every 10 minutes, if you have unsaved changes, Storyliner writes a full copy of the project into the *.storyliner/autosave* folder beside it. It keeps the 5 newest. You can change both numbers in *File ▸ Editor settings…*.
- If Storyliner closed unexpectedly, the next time you open the project it asks *Recover unsaved work?* with two cards side by side:
  - **Your unsaved work** (1), marked *Recommended*: when it was autosaved, how many changes it holds, and what they are in a few words — *Lost in a crash renamed · 1 fact added*. If the saved file has changed since — after a git pull, say — a warning inside this card says so.
  - **The saved file** (2): the project as it was last saved. The autosave isn't deleted if you pick it: *File ▸ Open an autosave…* brings it back later.

  Click a card to pick it. **Restore my work** opens your work — the main button, so *Enter* does it; with the saved file's card picked, *Enter* is **Open the saved file**. When there are several autosaves, *Older autosaves (N)* (3) unfolds them, each with what it changed; click one to put it in the first card.

  ![Recover unsaved work?: 1 Your unsaved work, recommended, with what it changed; 2 The saved file; 3 Older autosaves, folded](images/getting-started-recover.png)
- A restored autosave opens as unsaved changes. Nothing is written to your project until you save. A banner says so, with a *Save now* button.

![File ▸ Open an autosave…, listing an autosave made a moment ago with its one change and what it changed](images/getting-started-autosave.png)

To open any autosave by hand:

1. Choose *File ▸ Open an autosave…*.
2. Click the one you want. Each says when it was made, how many changes it holds and, in a few words, what they are beside the saved file.
3. Click *Open*. It opens on top of the project as unsaved changes. *Save* writes it to your project.

## Undo and redo

![Edit ▸ Undo Rename, and the status bar's ● Unsaved changes and Undo: Rename](images/getting-started-undo.png)

1. To take back the last thing you did, press *Ctrl+Z*, or choose *Edit ▸ Undo*. The menu item names the step, for example *Undo Rename*. The status bar's right end names it too.
2. To do it again, press *Ctrl+Y*, or choose *Edit ▸ Redo*.

- One step is one finished action: adding or deleting something, drawing an arrow, moving a group of nodes, changing a setting of the project.
- Typing in one box is one step. Leave the box, or pause for about a second, and the step is closed. So one undo takes back the sentence you just wrote, not one letter.
- Undo works while you're typing in the details panel too.
- There is one history for the whole project, shared by every tab. If the step you undo is somewhere else, Storyliner goes there and shows it.
- Saving doesn't clear the history. Closing the project does. Storyliner keeps the last 200 steps; you can change that in *File ▸ Editor settings…*.

## Details and tips

- **The same project open twice** — in two windows, say — is noticed. The second one opens read-only, and the status bar says *read-only*.
- **The file changed on disk** — by a git pull, or edited elsewhere. If you have nothing unsaved, Storyliner reloads it, keeps what you had open, and says so in a banner. Undo starts afresh from the new file. If you do have unsaved changes, a banner asks: *Keep mine* or *Take the new file*. The one you don't keep is saved as a copy in *.storyliner/autosave*, so neither is lost. Save while the file on disk has changed and Storyliner asks first, *The file changed on disk*: **Save mine over them** sets the file from disk aside as a copy in *.storyliner/autosave* — the *Saved* message names it — and then saves yours. Once the disk holds your version, the banner goes.
- **Play your story** at any moment with *Play ▸ Play (F5)*. It opens in a window of its own: see [Play mode and the playable HTML file](play-mode.md).
- **Shortcuts.** *Help ▸ Keyboard shortcuts* lists the main ones. Every one is on [Files, settings and keyboard shortcuts](files-and-settings.md).
- **Dialogs and menus answer the keyboard.** A dialog opens with the keyboard in it: *Enter* presses its main button, the one on the right, and *Escape* cancels. *Escape* only ever closes what's on top — a tooltip, a menu, the dialog — and with nothing open, it clears the selection. A question whose answer can't be undone — *Save mine over them*, say — has no main button: *Enter* presses nothing until *Tab* has put the keyboard on a button.

---
[Guide home](README.md) · [The project and the project map](project-and-map.md) →

Spec: §3 (releases and updates), §7 (layout), §7.1, §7.2
