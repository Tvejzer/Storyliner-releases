# Files, settings and keyboard shortcuts

This page says what Storyliner keeps on disk and where, which settings belong to the project and which to you, how to change the words the app uses, and lists the keyboard shortcuts, by where you use them. Any word it doesn't explain is in the [Glossary](glossary.md).

![File ▸ Editor settings…: autosaves, undo steps, how much the canvas fades, the selection box, blocking arrows into the same node, top to bottom, how conditions are written back, the panel layout](images/files-and-settings-editor.png)

## The project folder

A project is a folder. Inside it:

- **The project file** — *Rebellion in Tallon.quest*, say. It holds the whole project: every storyline, situation, line, character, fact and setting, and where you put each node. It's the file you save, and the one your version control keeps — the tool your team shares files through and keeps their history in, such as git.
- **translations** — one file per translation language, when there are any. Translating comes in a later version.
- **resources** — pictures, such as portraits. They are never copied into the project file; the project points at them.
- **import** — what importing left: the report on each outline you imported, and the mapping file that lists the old IDs beside the new. See [Importing](importing.md).
- **.storyliner** — yours alone, never part of the project. Tell your version control to ignore it. It holds:
  - *autosave* — the autosaves, and copies set aside when the file changed on disk (see [Getting started](getting-started.md));
  - *play* — your play mode run, so it's picked up where you left it (see [Play mode and the playable HTML file](play-mode.md));
  - *view.json* — how you look at the project: which [sections](glossary.md#s) and phase [boxes](glossary.md#b) are folded, which [comment](glossary.md#c) categories are shown, which tracks' phase boxes are shown, the [phase view](glossary.md#p)'s world state and the phase you're writing for, where you dragged the [project map](glossary.md#p)'s boxes and which of its kinds of arrow it hides, and whether you've seen the window your first [Validate](glossary.md#v) opens;
  - *lock.json* — says the project is open, so a second window opens it read-only (see [Lock](glossary.md#l)).

Saving is safe. Storyliner writes to a new file first and then swaps it in, so a crash mid-save never leaves half a file. It also checks that the file on disk hasn't changed since you opened or last saved it.

## Settings: the project's, and yours

There are two windows of settings, both in the *File* menu.

- *File ▸ Project settings…* — kept in the project file, so everyone who opens the project gets them. Changing one is one undo step.
- *File ▸ Editor settings…* — yours, for this app. They're never in the project and never part of undo.

### Change your editor settings

1. Choose *File ▸ Editor settings…*.
2. Change what you want. It takes effect at once. The numbers in brackets are where each starts:
   - *Autosave every — minutes* (10) and *Autosaves kept* (5);
   - *Undo steps kept* (200);
   - *Fade the rest when a node is selected — %* (60). 0 doesn't fade at all;
   - *Selection box — % of a node inside to count* (100) — how much of a node must be inside a box for it to count: the selection box, a section, a phase's box. 100 is wholly inside;
   - *Block arrows into the same node* — an arrow from a node can't be dropped back on that node;
   - *Top to bottom* — canvases and the project map run downwards;
   - *Write conditions back as*: *Both — each the way it was typed* (where it starts), *Words — and, or, not* or *Symbols — &&, ||, !*;
   - *Layout in use*, *Save layout…* and *Reset to default*, for the panels.
3. *Back to the defaults* puts the autosaves, undo steps, fading, the selection box and how conditions are written back as they started; *Top to bottom* and the layout stay as they are. *Close* when you're done.

These are yours too, set in the menus: *View ▸ Minimap*, *View ▸ Highlight paths*, *View ▸ Top to bottom*, *View ▸ Scrolling* (*Auto (touchpad or mouse)*, or always one of them) and *View ▸ Layout*. Play mode's window opens where you last left it, at the size you left it — that's kept for you as well.

### Change the project's settings

![File ▸ Project settings… on Kill the Dragon: its name, Templates and Voice-over, default timing, Menu text on options, Hierarchy, Extended links, where the player starts](images/files-and-settings-project.png)

1. Choose *File ▸ Project settings…* (or *Project ▸ Project settings…*).
2. On its *Project* tab:
   - *Project name*;
   - **Templates** — fields of your own on characters, locations, storylines, lines and the rest (see [Templates and fields](templates.md)). Off in a new project: they're hidden everywhere, and *Project ▸ Templates* is greyed. A project that already has fields or values of its own opens with them on. Turning it off loses nothing;
   - **Voice-over** — lines' timings, and the voice-over tools as they come. Off in a new project: timings are hidden, and play mode ignores them — lines wait for the player. A timing already in the file stays there;
   - *Default line duration — seconds* and *Pause after each line — seconds*, while voice-over is on — with no duration, lines wait for the player to read on; with no pause, there's none (see [Writing dialogue](dialogue.md));
   - *Menu text on options* (see [Writing dialogue](dialogue.md));
   - **Hierarchy** — where lines, Choices and Hubs may stand: *Strict* (the default), only in dialogues; *Free*, in storylines and situations too; *Warning only*, the same, with the validator listing each (see [Canvases, nodes and wires](canvases.md#lines-outside-a-dialogue-the-hierarchy));
   - **Extended links** — lets a Link point at a node on another canvas. Off in a new project (see [Canvases, nodes and wires](canvases.md#carry-on-somewhere-else-links));
   - *The player starts in* — where play begins (see [Locations and situation lists](locations.md)).
3. Its *Checks* tab switches kinds of check on and off for the whole project, and says which run all the time (see [The validator](validator.md)).
4. Click *Close*.

## The words the app uses

Every word Storyliner's screen uses for a kind of thing — *situation*, *storyline*, *dialogue*, *line*, *Choice*, *Hub*, *condition*, *fact*, *phase*, *character*, *location*, *template*, *Link*, *section*, *comment*, the toolbar's groups such as *Logic* and *Engine*, the panels and pages such as *Library* and *Project map*, and the rest — comes from one list: the file **names.json**, in the app's own code (`packages/editor/names.json`, beside the tooltips' words). Change a word there and the whole app says the new one: the toolbar, the menus, the tree, tabs and the path, nodes, the details, pages, dialogs, the validator's findings, tooltips, play mode and the playable file. Your projects don't change: their files, IDs and conditions keep their own names, so a project made before opens just the same.

To call situations *scenes*, say:

1. Ask Claude to change the word — "call situations scenes" — and rebuild the app. Or change it yourself: open `names.json`, find the line that starts with `"situation"`, and change only the words on the right — `one` (a scene), `many` (two scenes), `One` and `Many` (at the start of a sentence or on a button: *Scene*, *Scenes*), and `a` — the word before it, *a* or *an*. Never the name on the left: the app finds the word by it.
2. Rebuild: the next installer — a Windows run's, or a release — says the new word everywhere.

What stays: the words *you* gave things (a template you named *Situation* is yours), the outline format's own words when you import (an outline still says `## Situation:`), and this guide, which follows only when its words are changed with the list.

## Keyboard shortcuts

![Help ▸ Keyboard shortcuts: the main shortcuts in one list, which scrolls](images/files-and-settings-shortcuts.png)

*Help ▸ Keyboard shortcuts* lists the main ones. The tables below have the rest too, by where you use them. A menu item with a shortcut shows it beside its name.

### Files and the whole window

| Keys | What they do |
|---|---|
| *Ctrl+S* | Save (*File ▸ Save*) — in the play window too |
| *Ctrl+O* | Open a project (*File ▸ Open…*) |
| *Ctrl+Z* | Undo (*Edit ▸ Undo*) — while typing in the details panel too |
| *Ctrl+Y* or *Ctrl+Shift+Z* | Redo (*Edit ▸ Redo*) |
| *Ctrl+F* | Find (*Edit ▸ Find…*): the bottom panel opens on *Search* |
| *F5* | Play (*Play ▸ Play*): play mode's window opens, or comes to the front |
| *Shift+F5* | Play from the selected node (*Play ▸ Play from here*) |
| *Alt+←* / *Alt+→* | Go back / Go forward (*View ▸ Go back*, *View ▸ Go forward*) — from a text box too: what you typed is kept |
| The mouse's back and forward buttons | Go back / Go forward |
| *Escape* | Close only what's on top — a tooltip first, then the list beside a menu, the menu, or a dialog such as *Editor settings*. With nothing open, clear the selection |

### On a canvas

| Keys | What they do |
|---|---|
| *Ctrl+C*, *Ctrl+X*, *Ctrl+V* | Copy, cut, paste — but with words highlighted, such as an ID in the details panel, *Ctrl+C* copies those words |
| *Ctrl+D* | Duplicate: a copy below and to the right of the original |
| *Delete* or *Backspace* | Delete what's selected |
| *Ctrl+A* | Select everything on the canvas |
| *Ctrl+G* | Group the selection in a section |
| *Ctrl+Shift+G* | Ungroup a section |
| *Shift+click* | Add to the selection, or take out of it |
| *←* *→* *↑* *↓* | With a node clicked or a box drawn: move what's selected, 5 px a press — 20 px with *Shift*. Presses less than a second apart are one undo step |
| Drag on empty canvas | Draw a selection box |
| Drag with the right or middle button, or *Space*+drag | Move the canvas |
| Mouse wheel | Zoom (a mouse); on a touchpad, two fingers move and a pinch zooms |
| Double-click a situation or dialogue | Open it |
| *Ctrl+double-click* | Open it in a new tab |
| Double-click empty canvas outside the frame | Go up one level: what you came out of is selected, and in view |
| Double-click a name, a check… | Edit it on the canvas |
| Double-click anywhere on a line | Write its text, the caret where you clicked; *Ctrl+A* selects it all |
| Double-click the name above the frame | Rename what you're in |
| Drag from a pin — or near it, where the pointer is a cross — to a pin, or anywhere on a node with one way in | Draw an arrow |
| Drag from a pin to empty canvas | Pick a node from the menu that opens: it's added already connected. Inside a dialogue *Line* is lit, so *Enter*, or a click right where you let go, takes it |
| Click a pin | Select its node — a click never draws an arrow |
| *Alt+click* an arrow | Break it — near a pin too: only that arrow |
| *Alt+click* a pin, on the dot itself | Break every arrow on it |
| *Ctrl+drag* from a pin | Move its arrows to another pin — from a way in, onto anywhere on a node with one way in too |
| Click **⤢** | Fit the nodes to the view |
| Click the zoom figure between **+** and **−** | Back to 100%, where every canvas opens |
| Drag a toolbar button onto the canvas, or onto an arrow | Add that node there, or put it into the arrow |
| Drag a toolbar group (*Logic ▾*, *Engine ▾*…) onto the canvas | A small menu there asks which of its nodes to make; *Escape* makes nothing |
| Drag a situation from the left panel — its row (S) in the *Project* tree, or in *Situations* — onto a storyline's or a situation's canvas | Place it there |
| Drag a section by its name | Move it, with everything in it |
| *Alt+click* a comment's link line | Remove that link |

### Opening things

| Keys | What they do |
|---|---|
| Click in the left panel | Open it here — or in a new tab, when this tab shows another kind of thing |
| *Project ▸ Templates*, *Journal*, *Interface text*, or a page in the *Tools* menu — *Coverage grid*… | Open it in a tab of its own, at the right end of the tabs; chosen again, its tab comes forward |
| *Ctrl+click* — in the left panel, the [breadcrumb](glossary.md#b), search results, *Used by*, the problems list | Open it in a new tab |
| Double-click a storyline on the project map | Open it; *Ctrl+double-click* in a new tab |
| *Delete* on the project map | Delete the selected storyline, after asking |
| *←* *→* *↑* *↓* on the project map | Move the selected storyline's box, as dragging it does |
| *Delete* on a sheet or a list | Delete the selected row — an entry line, a one-liner, an engine event — after asking; a fact is retired instead |
| Double-click a [ghost](glossary.md#g) beside a [frame](glossary.md#f)'s pin | Go to what's on the other side of that door; *Ctrl+click* opens it in a new tab |

### Typing in a box

Most text boxes in the details panel keep your words as you type them. These keys are for the boxes that wait until you're done — a name or a line's words on the canvas, a code name, a condition:

| Keys | What they do |
|---|---|
| *Enter* | Keep what you typed |
| *Ctrl+Enter*, in a line's words — on the canvas or in the details panel | Keep them and start the next line, said by the other one in the talk (see [Writing dialogue](dialogue.md)) |
| *Escape* | Leave it as it was — with a tooltip or suggestions showing, the first *Escape* only closes them |
| *Shift+Enter* | A new line, in words on the canvas that can have several — a line's, say |
| *Tab* / *Shift+Tab*, in an option's name on a Choice or a Hub | Keep it and write the next option's name / the one before |
| *↑* / *↓* | Move through the suggestions |
| *Tab* or *Enter* | Take the suggestion |
| *Ctrl+Enter* | Keep a list of [assignments](glossary.md#a) — an Execution's — where *Enter* starts a new one |

### Search, in the bottom panel

| Keys | What they do |
|---|---|
| *Enter* | Go to the next result down the list — from the one you last went to, by a key or a click — and round to the top after the last |
| *Shift+Enter* | Go to the result before, up the list |
| *Escape* | Close the search, and the bottom panel with it |

### In a dialog

A dialog opens with the keyboard in it: in its first box, on its first choice, or else on its main button, ringed in blue so you can see it. While the main button is greyed — *File ▸ Open an autosave…* while it reads the list — the keyboard waits in the dialog itself, and *Enter* presses the button once it's live. The main button is the one on the right, with *Cancel*, if there is one, just left of it. In most questions that delete, the main button is the red one, so *Enter* deletes; *Ctrl+Z* brings it back. A question whose answer can't be undone has no main button: *Replace*, over a layout saved under the same name, and *Save mine over them*, over files changed outside Storyliner. The keyboard waits in the dialog and *Enter* presses nothing until *Tab* puts it on a button — *Cancel* first, the red one on its right; *Escape* cancels. *Delete the list …?* asks where its facts go instead, and opens on the first list it offers: *Enter* moves them there and deletes the list — *Ctrl+Z* brings that back too.

| Keys | What they do |
|---|---|
| *Enter* | Press the main button, wherever the keyboard is in the dialog — in a question with none, nothing until *Tab* is on a button |
| *Enter*, on another button | Press that button — *Tab* takes the keyboard to it |
| *Enter*, in a box of several lines | A new line; *Ctrl+Enter* presses the main button |
| *Escape* | Cancel — or close a dialog that only tells you something. Only the dialog on top closes: from *Save layout*, opened in *Editor settings*, you're back in *Editor settings* |
| *Tab* / *Shift+Tab* | Move between its boxes and buttons, staying inside it |
| *↑* / *↓* | Move through a question's choices |
| A click outside it | Close it, changing nothing |

As a dialog closes, the keyboard goes back where it was — but never onto a button in play mode's window, so *Space* goes on with the story there.

### In a menu

While a menu is open — one from the menu bar, a right-click menu, a toolbar button's ▾ list — the keys are its: nothing behind it moves, and no other shortcut works until it closes.

| Keys | What they do |
|---|---|
| *↓* / *↑* | Light the next item / the one before — greyed items are skipped, and after the last comes the first again |
| *→* | Open the list beside the lit item, its first item lit; in a menu of the menu bar, on an item with no list, go to the next menu |
| *←* | Go back from a list beside to its menu; in a menu of the menu bar, go to the menu before |
| *Enter* | Pick the lit item — or open its list |
| An item's first letter | In the menu a dropped arrow opens: light the next item starting with it — *C* for *Choice* |
| *Escape* | Close what's on top: a tooltip, then the list beside, then the menu. What's selected stays selected |
| Point at another menu's name, with one of the menu bar's open | Open that menu |

### In play mode's window

| Keys | What they do |
|---|---|
| *Space* or *Enter* | The next line — *Next* |
| *Alt+←* / *Alt+→* | Step back / forward one action |
| The mouse's back and forward buttons | Step back / forward one action |
| *F5* | Play — the window stays at the front |
| *Shift+F5* | Play from the node selected in the editor |
| *Ctrl+S* | Save the project |

## Details and tips

- **Your own shortcuts and themes** come after version 1.0.
- **Editor settings live** in Storyliner's own folder in your user profile. In the browser version, the browser keeps them.
- **git and other version control:** keep the project file and the *translations*, *resources* and *import* folders; leave *.storyliner* out.
- **The Help menu:** *Help ▸ About Storyliner* says your version and what changed in it. *Help ▸ Guide* opens this guide in your browser — the copy kept with your version's release, so it matches the app you have. A copy that didn't come from a release — one downloaded between releases — opens the newest guide, as the browser version does.

---
← [Importing](importing.md) · [Guide home](README.md) · [Glossary](glossary.md) →

Spec: §6.1, §7 (moving around, layout), §7.1, §7.2, §7.12, §8 (the play window)
