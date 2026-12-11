# Review Item IDs

`pr-review-and-document`, `gemini-review-integrator`, and `pr-review-resolver` follow these rules whenever they write the canonical review comment. Each skill tree ships an identical copy of this file.

Each item in the comment has an ID: its section's letter plus a number.

| Section | Letter | Example |
|---------|--------|---------|
| 🔴 Critical Issues | `C` | `C1` |
| 🟡 Important Issues | `I` | `I1` |
| 💡 Suggestions | `S` | `S1` |

## Rules

- Put the ID at the start of the item title (`<summary><b>I2. ✅ Title</b></summary>`), or in the `ID` column of a Suggestions table row (`| S3 | … |`).
- Refer to items by ID everywhere in the comment and when talking to the user. Never write `#2` for an item: GitHub links `#<number>` to the issue or PR with that number and leaves a cross-reference on it. Use `#` only for real issues and PRs, such as `deferred to #960`.
- In the Action Plan, give each item its own line that starts with its ID (`- [ ] I2: …`). A line without an ID is a plain task, not a review item.
- An ID never changes once posted, and a number is never reused.
- Never delete an item, or the next new item could reuse its number: mark it ⏭️ with the reason instead.
- To move an item to another section, mark the old one ⏭️ `Moved to C3` and add it to the new section as a new item.
- Keep IDs out of code comments and commit messages: they mean nothing once the PR is merged.

## Before every write

Run these steps, in order, on the content you are about to write. They also apply to status-only updates and empty refreshes, and they run again on the re-read content after a CAS conflict (`cache-write-comment.sh` exit `4`). These steps are the only changes to existing item text that those writes may make.

1. **Add letters to old numbers.** Older comments number items without a letter. In each of the three sections, put the section's letter in front of the number the item already shows: `16.` → `I16`, `1–5.` → `C1–C5`, table row `| 23 |` → `S23`. Keep the number even if the section does not start at 1: the comment and people already cite it. Rename a `#` column header to `ID`. Leave items that already have a letter alone.
2. **Fix old references.** Rewrite a reference to an item in this comment that names its section: `Important #20` → `I20`, `Critical 6` → `C6`, `Important 7、8` → `I7、I8`. Leave everything else unchanged, including any other `#<number>`: it may be a real issue or PR, an item in another PR's review, or a number from an agent's own report.
3. **Number new items.** Give each new item the highest number already used in its section plus one (count ranges and table rows), and append it at the end of that section. An old item that shows no number gets a number the same way but stays where it is.

## Reading the comment

Apply steps 1 and 2 as soon as you read the comment, so the IDs you show the user are the ones you will write. An Action Plan line that starts with an ID is the same item as that ID's entry in its section: handle it once. Show a line without an ID by its text, without inventing an ID.
