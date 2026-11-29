# Reading tools

A quest grows past what you can hold in your head. The reading tools find any word, show everywhere something is used, and let you read a dialogue or a whole [storyline](glossary.md#s) straight through, like a script. They are ways of looking: opening one changes nothing. The script view and the storyline view are **reading views**: nothing is typed on the page itself, but a line you click there opens in the details panel, where you can change it.

![The Search tab: the search box and its filters (1), the kinds of result (2), and the results (3); the line found is selected on its canvas](images/reading-tools-search.png)

## Find a word anywhere

1. Press **Ctrl+F**, or choose *Edit ▸ Find…*. The bottom panel opens on its **Search** tab, with the cursor in the box (1).
2. Type a word or a name. Results appear as you type.
3. Narrow them if you need to: pick a storyline in *Storyline: all* to keep only what's in it, pick a character in *Character: all* to keep only the lines they speak, and tick *Whole words* to match *dragon* but not *dragons*.
4. Click a kind of result to see only that kind (2): *Lines*, *Journal & text*, *Names*, *Facts* or *Comments* — each with how many it found. Click it again, or *All*, for all of them.
5. Click a result (3). Its canvas or page opens, with it selected; the other results on that canvas are outlined. On a canvas it's in the middle of the view, at 100% at least — a node, one of the frame's pins found by its name, or an arrow found by its comment. A trigger, engine event, occasion or game value opens its *Tools* page in a tab of its own, as the *Tools* menu does. The cursor stays in the search box, so **Enter** goes on from the result you clicked. **Ctrl+click** opens it in a new tab.
6. Press **Enter** in the search box to go to the next result, **Shift+Enter** to go back — down and up the list, and round from the last to the first. The tinted row is the one you went to last. **Escape** folds the panel away.

The list keeps the order it had when you typed: results on the canvas you were on come first, then the rest by where they are. So going to a result that opens another canvas never moves the rows.

A storyline's or a situation's own description or comment — the note under its frame — is shown, not selected: its canvas opens with the note in the middle, opened and outlined, and the details panel scrolls to it.

Search reads everything: the words of every line, with its [variants](glossary.md#v) and [menu text](glossary.md#m); names and [code names](glossary.md#c); [facts](glossary.md#f) and [phases](glossary.md#p); comments; the [journal](glossary.md#j), the [codex](glossary.md#c) and [interface text](glossary.md#i).

## Search by a field

When your templates give things fields (see [Templates and fields](templates.md)), you can search by them.

1. In the Search tab, open *Look in: everything* and pick what to look in — lines, characters, a kind you added.
2. Click **+ Filter**. Pick a field, a test (*is*, *is at least*, *has the words* …) and a value.
3. Add more filters if you need them. Every filter must hold.

## See everywhere something is used

![Used by for the fact winkel_invited_you: where it's read and where it's set (1), and the link to its fact view (2)](images/reading-tools-used-by.png)

1. Select something: a node on a canvas, a placed situation (a [placement](glossary.md#p)), a fact, a character.
2. Open the **Used by** tab of the bottom panel. Or right-click the thing and choose **Used by**.
3. The heading says, in words, what it is and where it's used — *main character · used in 3 places: speaks 2 lines in 1 dialogue, present in 1 situation*.
4. Below, the uses are listed by how they use it (1), one row per place. For a fact, where it's *set in* and where it's *read in*, in two groups. For a [situation](glossary.md#s), every place it's placed, with the pins wired there. For a character, each line they speak as a row of its own, with its words, then the options put on their [wheel](glossary.md#w), where they're present but silent, and the links to them. For a node, its heading is its words, and it lists what refers to it — a comment linked to it, a *Remove dialogue from* node — and, under *It names*, the facts, characters and storylines it names: click one for its own Used by.
5. Click a row to go there: a line opens its dialogue with the line in the middle. Uses on the canvas in front are outlined.

Used by follows what you select, and what the tab in front shows. Opened for one thing — from its right-click, or a *Used in N places ›* link on a sheet — it keeps that thing until you select something else or the tab shows something else. A click on one of its own rows keeps its list, so you can step through the rows one by one.

A Condition or Execution node's right-click offers *Used by: …* for the facts it names, and its details list them after *Facts it reads:* or *Facts it sets:* — click one for its Used by.

Every count of uses is the same count, wherever it shows: the *Used in N places ›* link on a sheet, the *N places* link beside a fact in a list of facts, *Used by — N* in a fact's details, the question before a delete, and Used by's heading. A place is one thing that uses it — a line, a node, a condition, an assignment, an item on a sheet, a placement — and a condition that names it twice is still one place. The *N places* link and the **Used by ›** button in a fact's details open the same list.

## Read one fact

![The fact view of winkel_invited_you: where it's set and where it's read (1); the fact itself, edited in the details (2)](images/reading-tools-fact-view.png)

A **fact view** shows one fact: what it starts as, everywhere it's **set** (with the value), and everywhere it's **read** (with the check made), in story order. It opens in the tab you're in — but from the *Facts* tab of the left panel, as anything there does: in this tab if it shows facts, otherwise in a new one.

1. Open it one of these ways:
   - *View ▸ Fact view…*, then pick the fact, phase or faction's [reputation](glossary.md#r).
   - **Open the fact view ›** at the top of Used by (2 in the Used by picture).
   - **Fact view ›** in the fact's details — **Ctrl+click** it for a new tab.
   - Double-click the fact in the *Facts* tab of the left panel.
2. Click a row to go there (1).
3. Change the fact itself in the details panel on the right (2): its code name, type, starting value and the rest.

## Read a dialogue as a script

![The script view of the Customs dialogue: lines one after another, and the choice with each option as an indented block (1)](images/reading-tools-script-view.png)

1. Open a dialogue's canvas.
2. Choose *View ▸ Script view*. Or click **Read as script ›** in the dialogue's details. It opens in this tab — **Ctrl+click** the button for a new one — or, if a tab already shows it, that tab comes forward.
3. The dialogue reads top to bottom, like a screenplay: who speaks, then what they say. At a [choice](glossary.md#c) or a [hub](glossary.md#h), each option is an indented block that starts with ▸ (1). When [Condition](glossary.md#c) nodes stand on an option's way, their checks follow its name in brackets.
4. Use the boxes at the top to show or hide **Variants**, **Executions and events** and **Comments**. The language list beside them shows the source language: translations come in a later version.
5. Click a line to change it in the details panel: its speaker is the heading, its words are in the box below. **Go to the line ›** there opens its dialogue with the line in the middle of the canvas. Click **open its canvas ›**, under the title, to go back to the graph.
6. In the [breadcrumb](glossary.md#b) at the top, click the storyline or a situation to read the whole storyline straight through from there (below).

## Read a whole storyline straight through

![The storyline view of Rebellion in Tallon: each situation in turn (1), its dialogues written in place, and a branch as an indented block (2)](images/reading-tools-storyline-view.png)

1. Open a storyline, or anything inside it.
2. Choose *View ▸ Storyline view*. Or click **Storyline view ›** in the storyline's details, which show on its canvas when nothing is selected, or on the project map when you select the storyline there. It opens in this tab, as the script view does.
3. Every situation the storyline places comes in the order the arrows run (1), each with its dialogues written as in the script view. A branch is an indented block (2). A situation reached a second time is named, not repeated.
4. Click a situation to open its canvas, a dialogue to read it on its own as a script, a line to change it in the details. **open its canvas ›**, under the title, goes to the storyline's graph.

Go back to a reading view — with **←** at the left of the breadcrumb, *View ▸ Go back (Alt+←)*, or by clicking its tab — and it's as you left it: scrolled as far, with the same boxes ticked.

## Read everything one character says

1. Choose *View ▸ Character view…* and pick a character.
2. Their sheet opens at *Everything they say*: every line they speak in a dialogue, grouped by storyline, situation and dialogue, each with its variants. Their entry lines and one-liners are higher up the same sheet. You can edit the lines right there. See [Characters](characters.md).

## Details and tips

- **Ctrl+click** a result, a row or a link to open it in a new tab and keep your place.
- *Export as document…* in the script and storyline views is greyed: documents come in a later version.
- To see how lines read in one moment of the game — a phase, a set of facts — use the phase view and world states: see [Phases](phases.md) and [Facts, conditions and world states](facts-and-conditions.md).
- The **Problems** tab, beside Search and Used by, is the validator's list: see [The validator](validator.md).

---
← [The journal, the codex and interface text](journal.md) · [Guide home](README.md) · [Play mode and the playable HTML file](play-mode.md) →

Spec: §7.11
