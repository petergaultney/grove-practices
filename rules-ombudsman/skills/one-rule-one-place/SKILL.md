---
name: one-rule-one-place
description: Use before adding, changing or moving any rule in your user's lemon docs (always-loaded instruction files, delivered docs, skills and overlays). Find every file that states the rule, edit only the one that owns it, and turn the other copies into pointers.
---

# One rule, one place

Each rule for lemons is stated in one file, and every other file points to it. Then changing a rule means editing one file, and two copies can never disagree. When copies drift, lemons follow whichever one they read last, and that is how most broken rules start.

## Before you edit

1. **Find every passage that states the rule,** in your own words and in the words the docs use:

   ```bash
   rg -n -i "<key words>" <your user's lemon docs>
   ```

   Search for the same idea in other words too: a rule restated in different words is still a copy.
2. **Find its owner.** If your user keeps a table of rule owners, it names the file. Otherwise the owner is the doc for the activity the rule governs, and an always-loaded file only when every lemon needs the rule in every session.

## Edit

- **Change the rule in its owner only.**
- **Turn every other copy into a pointer,** a line such as "Before X, read Y." An overlay, which lemonaid appends to a skill, can't import files, so its pointer is a sentence naming the path.
- **A new rule goes in the owner of its activity,** with a one-line "before X, read Y" pointer wherever a lemon must be reminded of it. If your user keeps a table of rule owners, add a row.
- **An always-loaded file needs your user's approval of the exact text** before you change it, since it reaches every lemon in every session.

## Check

- Run the search again, and make sure the rule now appears in one place, with pointers elsewhere.
- Check that every pointer and link you wrote leads somewhere.
- If a delivered doc's trigger or a rule-check pattern quotes the rule's opening words, check it still finds them.
