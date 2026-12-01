# Canvases, nodes and wires

A canvas is where you build the story: inside a storyline, a situation or a dialogue. You put nodes on it — lines, choices, conditions, placed situations — and wire them with arrows in the order they play. This page is how to make, connect, select and rearrange them.

![The canvas of the dialogue Talk to the dwarf at 100%: 1 the toolbar, 2 a line, 3 a Choice, 4 an arrow, 5 the frame's entry pin with its ghost, 6 the zoom buttons and the zoom figure, 7 the minimap](images/canvases-canvas.png)

## What's on a canvas

1. **The toolbar** along the top adds the nodes this canvas may hold. A storyline holds situations and the logic between them: Condition and Execution nodes and the like. A situation holds dialogues too. A dialogue holds lines, choices and hubs, logic of its own and dialogues inside it, but no situations. A **Link** goes on any canvas (below). Lines, Choices and Hubs go only in dialogues — unless the project's **Hierarchy** is Free (see *Lines outside a dialogue*, below). See *The toolbar's buttons and groups*, below.
2. **Nodes.** Each is a box: a line someone says, a Choice, a Condition, a placed situation, and so on. Its ways in are dots — *pins* — on its left side, its ways out on its right.
3. **Choices and Hubs** have one way out per option, each with its name.
4. **Arrows** go from a way out to a way in. The story follows them.
5. **The frame's pins.** The dashed box around everything — the frame — is the storyline, situation or dialogue you're in. Its own pins sit on the frame: entries on the left, exits on the right. They are its doors to the canvas around it. Beside a door, a faded *ghost* shows what's on its other side outside — what leads in to an entry, where an exit goes; double-click a ghost to go there. The canvas outside opens at 100% with what the ghost shows — a node, or one of that canvas's own pins — selected and slid into view; a ghost of a placed situation or a dialogue opens it instead.
6. **+, the zoom figure, − and ⤢.** **+** zooms in and **−** zooms out. The figure between them — *100%* — says how big the canvas is drawn; click it to go back to 100%, the reading size. **+** greys out at 200% and **−** at 10%, as far as they go. **⤢** fits the nodes to the view (below).
7. **The minimap** shows the whole canvas, small; the box is what's on screen. Drag in it to move around. *View ▸ Minimap* hides it.

## Move around

A canvas opens at 100%, the size you read and write at. If its nodes fit on screen at that size, they're in the middle. If they don't, it opens where the story starts: the frame's entry pins at the left, halfway down, and the rest a drag away. A tab you come back to — clicked, or with *Go back* — shows the canvas as you left it.

- Drag with the right or the middle mouse button, or hold *Space* and drag, to move the canvas.
- The mouse wheel zooms. On a touchpad, two fingers move the canvas and a pinch zooms. If Storyliner guesses your mouse or touchpad wrong, set it in *View ▸ Scrolling*.
- Double-click a placed situation or a dialogue to open it. *Ctrl+double-click* opens it in a new tab.
- Double-click empty canvas outside the frame to go up one level, all the way to the project map (see [The project and the project map](project-and-map.md)). *View ▸ Up one level* does the same. The canvas above opens at 100% with what you came out of — the placed situation, or the dialogue — selected, and slides along until it's in view.
- **⤢** fits the nodes: every node on the canvas, as big as fits beside the minimap, never bigger than 100%. The frame's far-off pins and their ghosts may be left out. The figure then says how big that is; click it to get back to 100%.

  ![The storyline The celebration after ⤢: all its nodes in view, and the figure between + and − saying 54%](images/canvases-zoom.png)

- *View ▸ Go back (Alt+←)* and *View ▸ Go forward (Alt+→)* return to what you had on screen before, like a browser's arrows. So do the ← → buttons at the left of the [breadcrumb](glossary.md#b) — the path above the canvas — and the mouse's side buttons. *Alt+←* and *Alt+→* work while you're typing in a box too, and what you typed is kept.

## Make a node

![A line selected and Line clicked on the toolbar: the new line goes into the line's arrow and the line after it moves right to make room; then the last line selected and Line clicked again: the new one comes beside it, wired, and the canvas slides to show it](images/canvases-new-node.gif)

1. Click a toolbar button. With one node selected, the new node comes **wired after it**: beside it on its right (below it, when the canvas is turned top to bottom), level with the way out it follows. If that way out already leads somewhere, the new node goes into that arrow — *A → B* becomes *A → new → B* — and what comes after it on that row moves right to make room. With nothing selected, or several things, it lands at the free spot nearest the middle of the view.
2. Or drag the button onto the canvas: the node lands where you let go. It isn't wired to anything, even with a node selected. A node with one way in and one way out — a line, an Execution and the like — let go on an arrow is put into it, and the row after it moves along to make room.
3. Or use the *Insert* menu, which works as a toolbar click. Or right-click empty canvas ▸ *Add here* and pick the kind: the node lands where you right-clicked. With one node selected it comes wired after it — into its arrow, if its way out already leads somewhere — but nothing moves to make room: it keeps the spot you chose.
4. Groups with **▾**, such as *Logic ▾* or *Engine ▾*, hold a few kinds: click the group and pick one in its list, or drag one from the list. **Drag the group itself** onto the canvas and a small menu opens where you let go, asking which of its nodes to make: pick one and it's made right there — onto an arrow, put into it. *Escape* makes nothing.

![Logic ▾ dragged onto a situation's canvas: a small menu where it was let go asks which of its nodes to make](images/canvases-group-drop.png)

### The toolbar's buttons and groups

![A storyline's toolbar with Dialogue ▾ open: Add dialogue to and Remove dialogue from, then Dialogue, Line, Choice, Hub and Break hub greyed (1)](images/canvases-toolbar.png)

On a storyline's or a situation's canvas, from the left:

- **Situation** — a new situation, placed here.
- **Dialogue ▾** — *Add dialogue to*, *Remove dialogue from*, *Dialogue*, *Line*, *Choice*, *Hub*, *Break hub*.
- **Logic ▾** — *Condition*, *Execution*, *Phase start*, *Phase end*, *Phase switch*.
- **Journal ▾** — *Quest* and *Journal*.
- **Location ▾** — *Add situation to*, *Remove situation from*.
- **Engine ▾** — *Engine event*, *Wait for trigger*.
- **Link**, **Section**, **Comment**.

On a dialogue's canvas it's the same, but *Line* and *Choice* are buttons of their own, right after *Dialogue ▾* — which there holds *Add dialogue to*, *Remove dialogue from* and *Dialogue* — then *Hub ▾*, with *Hub* and *Break hub*, all before *Logic ▾* and *Journal ▾*.

What this canvas can't hold stays in its place, greyed (1): point at it and its tooltip says where it can go. A storyline never holds a dialogue, so there *Dialogue* is greyed — it goes inside a situation or a dialogue. Under a Strict hierarchy, *Line*, *Choice*, *Hub* and *Break hub* are greyed on a storyline's or a situation's canvas — they go inside a dialogue. In a dialogue, *Situation* is greyed: situations go on a storyline's or a situation's canvas.

A node is wired from the first of the selected node's ways out that has no arrow yet — a Condition's *False* when its *True* already leads on. When the selected node has only one way out the new node can follow, and it already leads somewhere, the new node goes into that arrow: after a line, and after a placed situation or a dialogue with one exit too — even when that exit leads to the frame's own exit, such as a new storyline's *done*. When it has several ways out and every one already leads somewhere — a Condition with *True* and *False* both wired, a Choice with every option wired — the new node lands beside it, not wired. A Choice's or a Hub's options take only a line or a Condition. A *Section* or a *Comment* is never wired to anything.

A node made after one that's inside a section joins that section: if it lands outside the section's box, the box grows round it.

**A new node is ready to type.** What you'd write first is open with the keyboard in it: a line's text, the name of a dialogue, a situation or a section, a Choice's or a Hub's first option, a comment's text once you've picked its kind. Type straight away — keys typed before the box shows aren't lost. A node with nothing to type, such as a Break hub, is simply selected. A line made after another is said by the other one in the talk: see [Writing dialogue](dialogue.md).

### Where new things land

- **Never on another node or on an arrow** it isn't wired to: at least 24 px clear of every node — as drawn left to right and as drawn top to bottom — and clear of every arrow. Where you let go or right-click, if that spot isn't free, the nearest free one.
- **Always wholly in view.** If it would land off screen, or under the details panel, the minimap, the zoom buttons or the phase strip, the canvas slides along at the same zoom until all of it shows — leaving room beside it for the next one.
- **A text box still open** stays clear of its neighbours too: a line whose text box makes it taller is moved, if it must be, so the box covers nothing.
- **The description box under the frame** counts as the canvas: a toolbar button or an arrow let go there lands as if let go on the canvas.
- **Pasted** things go to the free spot nearest the middle of the view — or, pasted from the right-click menu, where you right-clicked; **duplicated** ones below and to the right of the original (see *Copy, paste, duplicate and delete*, below).

## Connect two nodes

![Two lines connected by dragging from the first's way out onto the second's words; then the second's way out dropped on empty canvas, the menu opening with Line lit, Enter, and the new line typed in](images/canvases-connect.gif)

1. Point at the way out of the first node — the dot on its right side. A little way round the dot the pointer turns to a cross: the dot catches the mouse in a ring wider than it's drawn. Press there and you start an arrow; the node doesn't move.
2. Drag onto the second node and let go. A node with one way in — a line, a Condition, a dialogue — takes the arrow anywhere on its box: on its words, its speaker, its option names. While you drag, the node that will take the arrow is outlined and its way in lit.

   ![An arrow carried from the player's line onto the narrator's line, the mouse still held: the narrator's line outlined in blue and its way in lit](images/canvases-taking.png)

3. To add a node that's already connected, drag from a way out and let go on empty canvas. A menu of nodes opens right there, under the pointer. Inside a dialogue, **Line** comes first and is lit, then **Choice**, and below a line the other kinds in the toolbar's order. *Enter*, or a click right where you let go, takes the lit item. *↑* and *↓* move the light, and so does an item's first letter — *C* for *Choice*; a click takes any item. After a Choice's or a Hub's option it offers only **Player line**, lit, and **Condition**. On a storyline's or a situation's canvas nothing is lit until you press *↓*, *↑* or a first letter; then *Enter*. A click where you let go, with nothing lit, just closes the menu. Low on the screen the menu opens upward from the pointer. *Escape* closes it and nothing is made.

   The new node lands where you let go — or the nearest free spot — and comes wholly into view. A line made this way is ready to type into straight away, and stays in view as it grows. Press *Enter* to keep the text.

- **One arrow per way out.** Drawing a new one from a way out that has one already replaces it. Undo brings the old one back.
- **A click on a dot only selects its node.** Arrows are drawn by dragging, never by clicking one dot and then another.
- **Into a placed situation:** with one entry, anywhere on its box. With several, on the entry you mean — its dot or its name. Let go anywhere else on such a box and no arrow is drawn: Storyliner says how many ways in it has, and to drop the arrow on the one you want.
- **Break an arrow:** *Alt+click* it, or right-click it ▸ *Delete arrow*. *Alt+click* on a dot itself breaks every arrow on it. Close to a dot, a click on an arrow is still that arrow's: a click selects it, *Alt+click* breaks only it, a right-click opens its menu. Only a press that drags there draws a new arrow.
- **Move arrows:** *Ctrl+drag* from a pin picks up its arrows and drops them on another pin. From a way in, you can also drop them anywhere on the box of a node with one way in — even on its way-out dots.
- **Put a node into an arrow:** right-click the arrow ▸ *Insert node here*, and pick the kind in the list beside it. The new node goes in where you right-clicked, selected, and what comes after it on that row moves right to make room; a line's text is ready to type. Or drag a toolbar button onto the arrow. An arrow that runs back, or into the frame's exit, makes no room: the new node goes to the nearest free spot, level with the node before it.
- **Loops are fine** — back to the tavern, try again. But an arrow can't go from a node straight back into itself while *Edit ▸ Block arrows into the same node* is ticked — and it's ticked to begin with.

## Carry on somewhere else: Links

A **Link** is a small node that points at another node. Arrows into the Link carry on at that node, as if they were drawn to it — in play, in the playable file, and in every list and check. Use one instead of a long arrow across the canvas, or to go through a part of the story again without copying it: a dialogue is used again by linking to it.

![A Link in the Ealdorman's talk: the option Say that again leads to it (1), and it carries on at the Narrator's line about Lance, which shows ← 1 link (2); in the details, Carries on at (3)](images/canvases-link.png)

1. Click **Link** on the toolbar (or *Insert ▸ Link*). With one node selected it comes wired after it, as any new node does (1).
2. In the details, pick where it **Carries on at** (3): any node on the same canvas except a section, a comment or another Link. Until then the Link says *unfinished* and the problems list counts it.
3. The Link now shows the node's words and kind — *→ The Ealdorman says that Lance is a blacksmith's apprentice… · line*. The node it points at shows **← 1 link** above it (2).

- **Double-click a Link** to go to its node; *Ctrl+double-click* opens it in a new tab. Click **← N links** on a node to go to the Link — with several, pick one from the list.
- **Delete the node a Link points at** and the Link stays, saying *points at nothing*: the validator lists it as a broken reference until you point it somewhere else, or delete it.
- **Extended links.** With *File ▸ Project settings…* ▸ **Extended links** ticked (it's off in a new project), a Link can point at a node on another canvas: in another situation, or inside a dialogue. In its details, type a few words under **Or find a node anywhere** and click the node. A Link that enters another situation is drawn as *Extended link*, with that situation's exits as its ways out — wire them as you'd wire a placed situation's. When the node has several ways in, pick the one under **Enters by**. A storyline's nodes can't be reached from outside it, nor a situation that places the Link's own.
- **Turn Extended links off** and the ones you made stay and still play; the validator warns of each, with **Turn on Extended links** as its fix.

## Lines outside a dialogue: the hierarchy

*File ▸ Project settings…* ▸ **Hierarchy** says where lines, Choices, Hubs and Break hubs may stand:

- **Strict** — the default — only in dialogues. On a storyline's or a situation's canvas they're greyed in the toolbar's *Dialogue ▾* list (1), and their tooltip says they go in a dialogue.

  ![A situation's toolbar under a Strict hierarchy, Dialogue ▾ open: Line, Choice, Hub and Break hub greyed (1)](images/canvases-hierarchy.png)

- **Free** — in storylines and situations too. Lines, Choices and Hubs that stand outside a dialogue play as if they were in one of their own, from the first of them until the flow leaves them, with the same rules for who speaks.
- **Warning only** — as Free, and the validator lists each one as *stands outside a dialogue*, with **Wrap in a dialogue** as its fix: it puts that node, and the lines, Choices and Hubs wired to it, into a new dialogue in their place.

Set it back to Strict and nothing is lost: the lines outside a dialogue stay and still play, and the validator says so.

## Select

1. Click a node to select just that node, even when an arrow was selected before. Its details show on the right.
2. *Shift+click* adds a node or an arrow to the selection, or takes it out.
3. Drag on empty canvas to draw a selection box. It takes in what's wholly inside it — the project's setting *Edit ▸ Selection box: 100% inside…* says how much must be inside — and lets go of an arrow that was selected.
4. *Ctrl+A* selects everything on the canvas.
5. *Escape* lets go of the selection. With a menu or a tooltip open, *Escape* closes only that, and the selection stays.

With several things selected, the details panel says what they are, by kind — *3 lines*, *1 choice* — and a click on one kind narrows the selection to it, so you can change them all at once. *Edit ▸ Select only* does the same.

With a node clicked, or a box drawn round several, the arrow keys move what's selected — 5 px a press, 20 px with *Shift*. Presses less than a second apart are one undo step. A selection made with *Ctrl+A* after a click on empty canvas, or from Search or Used by, doesn't move with the keys: draw a box round it instead.

With one node selected, it keeps its thick outline; everything on the canvas that leads to it, and everything it leads to, gets a thinner, paler one, and the rest fades. *View ▸ Highlight paths* switches that off.

## Edit on the canvas

Double-click what a node shows to change it right there: a line's text or speaker, an option's name, a dialogue's or a situation's name, a pin's name, a comment, a Condition's check, an Execution's assignments. *Enter* keeps it; *Escape* leaves it as it was. Each change is one undo step.

- **A line:** double-click anywhere on it — its words, or anywhere beside them on its box — and its text opens with the caret where you clicked, nothing selected, so you can write on from there. *Ctrl+A* selects it all, to write it over. Double-click its speaker's name to change who speaks. *Ctrl+Enter* keeps the text and starts the next line: see [Writing dialogue](dialogue.md).
- **Names, comments, checks:** they open with everything in them selected, so what you type replaces it.

Double-click the name above the frame to rename what you're in.

A name can't be left empty. Empty one on the canvas and press *Enter*, and Storyliner says why and keeps the name it had. In the details panel, a note under the box says so while it's empty, and the old name comes back when you leave the box.

## Sections and comments

![The section Choosing a side around two placed situations](images/canvases-section.png)

- **A section** is a box that groups nodes under a heading. Select the nodes and press *Ctrl+G* (*Edit ▸ Group in section*), or click *Section* on the toolbar. Drag a section by its name to move it with everything in it; double-click the name to rename it. Click **▾** beside the name to fold it into a bar, and **▸** to unfold it — that's only for you. *Ctrl+Shift+G* (*Edit ▸ Ungroup*) takes it away and leaves what was in it.
- **A comment** is a note on the canvas. Click *Comment* on the toolbar and choose its kind — its category. *VO direction* and *Translator note* sit in a yellow dashed [WIP](glossary.md#w) box wherever they're listed — in a drop-down, *(WIP)* follows the name; on the canvas itself, never: such notes are kept and shown like any other, but nothing uses them yet; with voice-over and translation, they'll go to the actors and the translators. *Comments ▾* on the toolbar, or *View ▸ Comment categories*, shows and hides each category, only for you; while some are hidden, the button says how many of them show — *Comments 4 of 5 ▾*. To tie a comment to nodes, select it and them, right-click the comment ▸ *Link to the other selected nodes and arrows*.
- **Colour:** right-click a node ▸ *Colour*.

## Copy, paste, duplicate and delete

![The right-click menu of two selected situations: Cut, Copy, Duplicate, Group in section, Make situation of 2 nodes, Move to… and more](images/canvases-menu.png)

- *Ctrl+C* copies, *Ctrl+X* cuts, *Ctrl+V* pastes at the free spot nearest the middle of the view. They're in the *Edit* menu and on the right-click menu too: right-click empty canvas ▸ *Paste* puts it where you right-clicked, or at the nearest free spot.
- *Ctrl+D* — *Edit ▸ Duplicate* — puts a copy below and to the right of the original, clear of it and of its arrows. Several nodes are duplicated as a group, keeping their places to each other. A duplicated dialogue or situation is named *… (copy)*.
- A copy is a new, separate thing. Cut and paste is a move: it stays the same thing, so whatever pointed to it still does.
- Pasting a placed situation makes a new situation, *… (copy)*. To place the same situation again, use *Edit ▸ Paste as placement*.
- Pasted where it can't go — lines into a storyline, say — what you paste is wrapped in a dialogue, or a situation, that can hold it. Arrows that ran between what went inside it and what stayed out are dropped, and a window lists each one in words — *choice, option “Bribe them” → condition* — so you can wire them again through its pins. **Close** keeps the paste; **Undo the paste** takes it back.

  ![The window after a Choice, a Condition and two lines were pasted onto a situation's canvas: the arrows the paste dropped, each in words, with Undo the paste and Close](images/canvases-paste-dropped-arrows.png)

- *Del* — the Delete key — or *Edit ▸ Delete* deletes what's selected. A node's arrows go with it; if it had one arrow in and one out, those are joined, so the chain stays whole.
- Deleting a placed situation removes only that placement: the situation stays in the *Situations* list. *Delete situation everywhere…* on its right-click removes it from the whole project, after showing where it's placed.

## Break open and move

These are in *Edit ▸ Restructure*, and on the right-click menu of a selection. Each is one undo step.

- **Make situation:** the selected nodes move into a new situation, placed where they were. Arrows that crossed the selection's edge become its pins. In a dialogue it's *Make dialogue*: the nodes go into a new dialogue inside it.
- **Break open:** a placed situation's contents come out onto this canvas, wired where its pins were, with a section left around them. It's on the placed situation's right-click, and asks before it does it. If the situation is placed in other places too, a copy is broken open for this spot only, and the others are left alone. A dialogue inside a dialogue breaks open the same way.
- **Split dialogue:** inside a dialogue, the selected nodes move into a new dialogue, wired through pins. It's placed beside the first dialogue, clear of its neighbours. The first dialogue gets a way out more, so it grows a little; whatever that would crowd moves aside, in the same undo step.
- **Make situation of a section:** right-click the section ▸ *Make situation of it*, or *Edit ▸ Restructure ▸ Make situation of section*. The section becomes a situation, with its name.
- **Move to…:** moves the selection into another storyline, situation or dialogue. Arrows that would have to cross into the other canvas are dropped; a message says how many, so you can rewire them through pins.
- **Auto-arrange** lays out the selected nodes — or the whole canvas, with one node or none selected — left to right in the order the arrows run.

## Top to bottom

![The storyline The celebration drawn top to bottom, fitted with ⤢](images/canvases-turned.png)

1. Choose *View ▸ Top to bottom*. Every canvas and the project map turn a quarter: the story runs down. Ways in are on top of each node, ways out at the bottom. The canvas in front is shown as it would open: its nodes in the middle, or where its story starts. The picture was taken after a click on ⤢.
2. Choose it again to go back to left to right.

It's only how you see it: turning changes nothing in the project, and other people keep whichever way they chose. A node you move while turned keeps that place for the top-to-bottom view. Right-click it ▸ *Back to the automatic place*, or right-click the canvas ▸ *Everything back to automatic places*, to forget it.

## Details and tips

- **⤢ fits the nodes** when you're lost; a click on the figure between **+** and **−** brings you back to 100%.
- **A jump** — from Search, the problems list or play mode — shows its node at 100% at least, in the middle of the view. A Search hit on one of the frame's pins — on its name — or on an arrow's comment, and a problem on a pin, centre that pin or that arrow the same way.
- **A new pin:** **+** beside *Entry pins* or *Exit pins* in a storyline's, situation's or dialogue's details adds one, selected, its name ready to type.
- **Hover on empty canvas** for a couple of seconds: a tooltip says how to move around.
- **A double-click is never followed by a stray click,** so a touchpad's accidental triple-click does nothing.
- **Where arrows cross,** the lower one has a little gap. Point at an arrow and it turns bold, and the others fade after a moment.
- **Drag a character** from the *Library* onto a dialogue's canvas to add a line they speak, where you let go, its text ready to type.
- **Drag a situation** — its row (S) in the *Project* tab's tree, or in the *Situations* tab — onto a storyline's or a situation's canvas to place it there again. Only situations drag: a storyline's or a dialogue's row stays put.

---
← [The project and the project map](project-and-map.md) · [Guide home](README.md) · [Writing dialogue](dialogue.md) →

Spec: §4.6, §4.7, §4.18, §4.19, §7 (the canvas), §7.3, §7.4, §7.5, §7.6
