# The validator

The validator checks your project without playing it. It finds what can't run as written — a missing speaker, a broken reference — and what looks like a hole: a line that leads nowhere, a [fact](glossary.md#f) set but never read. It runs when you ask — **Validate** — and lists each thing it finds — a [finding](glossary.md#f) — in the **Problems** tab, until you validate again.

## Validate

1. Click **✓ Validate** on the bottom panel's bar, beside the **Problems** tab. Or choose *Tools ▸ Validate*.
2. The first time in a project, Storyliner shows which checks it runs first, as a window. Untick a kind to leave it out, or tick **Check all the time** (1) for the checks you want kept up to date as you edit — see [Check all the time](#check-all-the-time). Click **Continue** (2).

   ![The window the first Validate opens: Check all the time (1) and Continue (2)](images/validator-first.png)

3. The **Problems** tab opens with what it found, and says when: *Validated at 14:05*. Next time, **Validate** checks at once, without the window. Whether you've seen it is kept in your own view settings, beside the project.

Until you validate, the Problems tab says *Not validated yet*, and nothing is marked on the canvas.

![The Problems tab after a Validate: the Validate button (1), the chips (2), a finding (3), and its details (4)](images/validator-problems.png)

## Look at what it found

1. The findings come in groups — *Structure*, *State*, *Links*, *Phases*, *Hygiene* and *Game data* — and inside each group, by kind of check. Click a group's or a kind's title to fold it. The count on the canvas toolbar, such as *22 problems*, opens the same tab; the status bar shows the same count.
2. Click a chip (2) to see **All**, only the **Errors** or only the **Warnings**. Type in *Filter…* to narrow the list.
3. Click a finding (3). Storyliner goes to it — on a canvas, the node or the frame's pin it's about is selected, in the middle of the view — and its details open on the right (4): what's wrong, which check found it and why it matters, where it is, and how to fix it.
4. Once you've clicked a finding, press **Enter** for the next one, **Shift+Enter** for the one before.

## Fix a finding

1. Click the finding. A row whose fix changes something ends in **Fix ›**; one whose fix only goes to the location, in **Go there**.
2. In its details, under **Fix**, click a fix if it offers one — *The game uses this fact — stop reporting it*, *Assign speakers…*, *Open the fact …*, *Wrap in a dialogue* for a line outside a dialogue, *Turn on Extended links* for a Link that reaches another canvas while they're off, and others.
3. Or click the location under **Where** and fix it by hand.
4. A moment after you stop typing, the finding is **struck through**: it's no longer true. It leaves the counts at once, and the list at the next **Validate**.

![A warning fixed: struck through, then gone at the next Validate](images/validator-fixed.gif)

A fix that changes the project is an ordinary edit: **Ctrl+Z** undoes it, and the finding is no longer struck through. Something new you break shows at the next **Validate** — or at once, for a kind you check all the time.

## Spot findings on the canvas

![A node with a warning: its badge, ! at its top right](images/validator-badge.png)

A [node](glossary.md#n) on a canvas with a finding wears a badge at its top right: **!** for a [warning](glossary.md#w), **×** for an [error](glossary.md#e). Hover over the badge to read what's wrong. A finding on a sheet or a page has no badge: find it in the Problems tab, and click it to go there.

To take the badges off while you work, click **Hide from canvas** on the bottom panel's bar. The list stays. **Show on canvas** brings them back; so does the next **Validate**.

## Check all the time

Some kinds of check are worth keeping up to date as you write: a line with no speaker, a TODO left in. Those can run all the time, the way every check did before 0.4.7.

1. Choose *File ▸ Project settings…* and click **Checks**.
2. Tick **all the time** beside a kind (3, in the picture below). Its findings now follow your edits a moment after you stop typing, with no **Validate** — new ones appear, fixed ones go.
3. Or tick **Check all the time**, at the top, for every kind at once. It's off to begin with: on a big project, checking everything as you type can slow the editor down.

This is saved in the project, so everyone works the same way. Each change is one undo step.

## Switch off a kind of check, for everyone

![Project settings ▸ Checks: the Checks tab (1), a group of checks with their counts (2), and a kind's all the time box (3)](images/validator-checks.png)

1. Choose *File ▸ Project settings…* and click **Checks** (1).
2. Every kind of check is listed under its group, with how many findings the last **Validate** found (2).
3. Untick a kind to switch it off. Its findings leave the list and the counts. Click **all on / off** to switch a whole group.

Or switch off a warning's kind from the warning itself:

1. In its details, click the *Switch off …* link that names its kind — or right-click its row and choose the same.
2. Storyliner asks once, saying how many findings will leave the list. Click **Switch off**, or press **Enter**; **Escape** cancels.
3. The details then offer *Switch … back on*, which switches it on again at once, without asking. *Project settings ▸ Checks ›*, under it, opens the Checks tab with that kind's row lit.

This is saved in the project, so everyone sees the same list. Switching a kind off, or back on, is one undo step.

## Details and tips

- **Errors** mean the story can't run as written: a broken reference, a condition left as a draft, a line with no speaker. An error can't be switched off. It stays listed until it's fixed.
- **Warnings** are everything else. A warning's kind can be switched off — from its details or its row's right-click.
- The counts on the toolbar, the tab and the status bar leave out what's struck through and what's switched off.
- Suppressing one finding with a note is gone since 0.4.7: switch its kind off, or hide the badges from the canvas. Notes kept by an older version are dropped quietly.
- A fact ticked *The game writes it too* in its details is never reported as read but never written, or written but never read: the game may do either.
- When your project has named world states, the phase checks run in each of them too. See [Facts, conditions and world states](facts-and-conditions.md).
- Checks for translations and recordings come in a later version; they show greyed in the Checks tab, each in a yellow dashed [WIP](glossary.md#w) box whose tooltip says what it will find.
- Importing a quest shows the validator's findings in its report. See [Importing](importing.md).

---
← [Play mode and the playable HTML file](play-mode.md) · [Guide home](README.md) · [Importing](importing.md) →

Spec: §9
