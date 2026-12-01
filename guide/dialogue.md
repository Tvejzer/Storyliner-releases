# Writing dialogue

A dialogue is a conversation, written as lines wired one to the next on its own canvas. Choices and hubs give the player options; variants let a line change with the world, so you write a line once and it reads right in every part of the story.

![A line selected in the Ealdorman's talk in Kill the Dragon: the line on the canvas, its speaker and text, and its variants in the details](images/dialogue-line.png)

1. The line on the canvas. 2. Its speaker and its text, in the details panel. 3. Its variants: other versions of the line, each for a moment in the story.

## Make a dialogue

1. Open a situation's canvas: click the situation in the Project tab, or double-click its box on the storyline's canvas.
2. Click **Dialogue ▾** on the toolbar above the canvas and pick **Dialogue**, or drag it from the list onto the canvas. Its name is open, ready to type: type it and press **Enter**.
3. Double-click the new dialogue to open its own canvas. That's where its lines go.

A dialogue has one way in and as many ways out as you need. A linear talk is a short chain of lines; a talk with choices fans out and either joins up again or leaves by different exits.

## Write a line

1. On a dialogue's canvas, click **Line** on the toolbar: its text is open, ready to type. With a line selected, the new one comes wired after it. Or drag from a node's way out and let go on empty canvas: a menu opens under the pointer with **Line** lit — after an option, **Player line** — so **Enter**, or a click right where you let go, makes it. The new line arrives already wired, ready to type.

   ![The menu an arrow dropped on empty canvas opens, after the line Goodbye: Line lit under the pointer, Choice, then the other kinds](images/dialogue-make-menu.png)

2. Type its words. **Enter** keeps them, **Shift+Enter** starts a new row in the text, **Escape** leaves it as it was. To change them later, double-click the line — on its words, or anywhere beside them on its box — and write right there: the caret is where you clicked. **Ctrl+A** selects all of it, to write it over.
3. To say who speaks, type the name and a colon in front: *Ealdorman: Good evening, stranger.* Storyliner sets the speaker and keeps only the words. *player:* and *narrator:* work too.
4. A name that isn't a character yet stays in the text for now, and as you keep the text an offer appears right at the line: **Create character “…”**. Keep the text with **Enter** and the offer has the keyboard: **Enter** again, or a click on it, makes them and has them say the line; **Escape**, or **Keep as text**, keeps the name as part of what's said. Leave the text with a click instead and the offer shows without the keyboard, until your next click. They're a minor character — no sheet to fill in; see [Characters](characters.md). What you typed and the new character are one undo step. If two characters have that name, the offer asks **Which …?** instead: pick who says it.

![A line on the Ealdorman's talk's canvas with "Old guard: Halt!" just typed: right at the line, Create character “Old guard” with the keyboard on it, the note saying what a minor character is, and Keep as text](images/dialogue-create-character.png)

## Write a talk from the keyboard

![The Ealdorman's greeting double-clicked and written on, then Ctrl+Enter: a line of the Player's starts after it, put into the arrow on to Goodbye, which moves along; Ctrl+Enter again: the Ealdorman's answer; Enter keeps the last](images/dialogue-next-line.gif)

1. Write a line's words on the canvas.
2. Press **Ctrl+Enter**. The words are kept and the next line starts: wired after this one, beside it, selected, its text open. With the canvas turned top to bottom (*View ▸ Top to bottom*) it comes below it instead, so the talk runs down the column. If the line already led somewhere — to another line, a Choice, the dialogue's exit — the new one goes into that arrow, and what comes after it moves along to make room. A line made after one inside a section stays in that section: its box grows round the new line.
3. Write it, press **Ctrl+Enter** again, and so on. **Enter** keeps the last one and starts nothing.

**Who says the next line:** the other one in the talk. After anyone but the player — the narrator too — the player. After the player, the last one before them who isn't the player: the one they're answering. When the player speaks first, with nobody before them, it's whoever last spoke in the situation besides them.

- **In the details panel** it works the same: **Ctrl+Enter** in a line's text box makes the next line on the canvas, and the keyboard goes into its text box in the panel.
- **A name in front** — *Lance: Hello.* — is taken as the speaker first, and counts for who says the next line. A name that isn't a character yet doesn't stop you: the next line starts at once, and **Create character “…”** waits at the line before, for a click.
- **Undo:** **Ctrl+Enter** is two undo steps — the words you wrote, then the new line. Change your mind in the new line: **Escape**, then **Ctrl+Z** takes it away, and the words before stay.

The details panel offers **Create character “…”** under the line's text too. You can also pick the speaker there, under **Speaker**, or double-click the speaker's name on the line's box and type it there; a new name offers **Create character** in both. A line with no speaker is shown in the problems list until it has one (see [The validator](validator.md)); *Tools ▸ Assign speakers…* gives many lines a speaker at once.

## Give the player a choice

![A Choice in the Ealdorman's talk: its options on the node, an option condition after one of them, and the options in the details](images/dialogue-choice.png)

1. Click **Choice** on the toolbar, or pick it in the menu a dropped arrow opens — *C*, then **Enter**. The Choice (1) is structure only: one pin per option.
2. Its first option's name is open on the canvas, ready to type. The name is what the menu shows the player: *Ask about Lance's sister*. **Tab** keeps it and opens the next option's name, **Shift+Tab** the one before; after the last, **Tab** closes it and leaves the Choice selected.

   ![A new Choice after the line Goodbye: its first option named Ask about the dragon, and Tab has opened the second, half typed](images/dialogue-choice-names.png)

3. The names are in the details panel too, under **Options — what the menu shows** (3). On the menu the player reads each option's name — or the menu text of the line it reaches, with *Menu text on options* on; once it's picked, that line is said. Click **+** to add an option: its name is ready to type, selected. **Tab** goes from one name to the next, past the **×** beside each. Drag **⋮⋮** to change the order.
4. Wire each option's pin to the line the player says when they pick it. That line is spoken, so it can have variants like any line.
5. To show an option only sometimes, put a **Condition** node between its pin and its line (2). On the canvas it is drawn as an *Option condition*. When its check is false and nothing is wired to *False*, the option isn't offered at all.

An option with no condition always shows.

## Let the player ask about anything: hubs

![A Hub in Rebellion in Tallon's tavern contact: the hub, a start line of one of its branches, its options and its settings](images/dialogue-hub.png)

A hub is the "ask me about anything" node (1). Options branch off it; when a branch ends without an arrow, the talk comes back to the hub, which remembers which options were used.

1. Click **Hub ▾ ▸ Hub** on the toolbar and name its options, as for a Choice: on the canvas, its first option's name is open; in the details panel (3), **Tab** goes from a name to its once-used list and on to the next name.
2. For each option, pick what happens once it has been used: it **disappears**, **greys out** (still there to pick, marked as heard), or **stays** as it was. A new option greys out.
3. Under **What it remembers** (4), choose **Forgets when the conversation ends** or **Keeps it for good** — "you asked me that already".
4. Under **When every option has been used**, choose **Leave by the exit on its own**, or **Carry on until a Break Hub**.
5. To let the player leave whenever they like, add an option such as *Goodbye* and wire it to a Break hub node — **Hub ▾ ▸ Break hub** on the toolbar. A Break hub leaves the hub and carries on from its own way out.

Lines in a branch show their part on the canvas: the *start line (hub)* an option leads to (2), lines in the branch, and the *end line (hub)* after which the talk goes back. An end line's **Back to the hub** box in the details is ticked; untick it and a Break hub is put after the line for you.

In a hub that keeps what's used for good, a start line offers **+ Asked again** in its details: what is said when the player picks that option again — later in the same conversation, or in a later one.

## Make a line change with the world: variants

1. Select the line. In the details panel, find **Variants — the first whose label is true wins**.
2. Click **+**. A new variant goes on top, its label ready to type.
3. Type its label — a condition, such as *quest.KillTheDragon.knows_about_sister* — and its text. Autocomplete helps with the names; see [Facts, conditions and world states](facts-and-conditions.md).
4. Drag **⋮⋮** to put the variants in order. The order is the priority: the first variant whose label is true is the one said, in place of the line's own text.
5. Under **Preview — which one plays**, click a fact to switch it and see which version would play. The preview changes nothing in the project.

A variant always replaces the whole line, never adds to it, so every line the player hears is one piece: one translation, one recording. The line's own text is the fallback, said when no label is true. Tick **Phaseless — ignore variants, always use the text** for interface lines and traders.

## Details and tips

- **Menu text.** A Choice or Hub menu shows each option's name. With *File ▸ Project settings…* ▸ **Menu text on options** ticked, the line an option leads to can have a menu text of its own, with variants, and the menu shows that instead — so an option's wording can change with the world. A wheel's options always have a menu text: see [Characters](characters.md).
- **Timing** — only while **Voice-over** is ticked in *File ▸ Project settings…*; off, as in a new project, timings are hidden and play mode ignores them, so every line waits for the player. Under **Timing**, **Duration — seconds** is how long a line stays before the talk goes on by itself; **Pause after** adds a wait after it. Left empty, the line uses the project's defaults — *File ▸ Project settings…* ▸ **Default line duration — seconds** and **Pause after each line — seconds**. With no duration anywhere, the line waits for the player.
- **Markup.** A line can hold a little markup, shown as written on the canvas and as styled text in play mode:

  | Written | Means |
  |---|---|
  | `*words*` | emphasis |
  | `**words**` | strong emphasis |
  | `{player_name}` | a value the game fills in when it plays — a game value |
  | `[pause 0.5]` | a pause, in seconds, before the rest of the line |

- **Game values.** A `{placeholder}` has to be declared first: *Tools ▸ Game values* — it opens in a tab of its own — then **+ New game value**. Give it a [code name](glossary.md#c): what you write between the { } in a line. Then pick its type, text or number, and give it a test value, which play mode shows in its place. Changing a game value's code name later rewrites every `{placeholder}` that uses it.
- **Conditions and facts in a talk.** A **Condition** node sends the talk down one way or another; an **Execution** node sets facts as the talk passes. Both are in the toolbar's **Logic ▾**; see [Facts, conditions and world states](facts-and-conditions.md).
- **A dialogue inside a dialogue.** Select some nodes and use *Edit ▸ Restructure ▸ Make dialogue* to give part of a talk a box of its own. It plays exactly as if its lines stood in the dialogue around it.
- **See it play.** Select a line and press **Shift+F5** — *Play ▸ Play from here* — to play the talk from there in play mode's own window. See [Play mode and the playable HTML file](play-mode.md).

---
← [Canvases, nodes and wires](canvases.md) · [Guide home](README.md) · [Characters](characters.md) →

Spec: §4.8, §4.9, §4.10, §4.11, §4.15 (game values), §5.3, §7.5, §7.10
