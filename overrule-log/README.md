# Overrule log

This page is not part of the open kit. It is shared for reading, and you may keep such a log for your own use. The terms are in [LICENSE.md](../LICENSE.md).

A log for the decisions you take against the advice of the artificial intelligence (AI). Over time it shows whether the advice runs too cautious for your work, and whether your own calls hold.

Copy the table and add one row per decision. [3 example rows](example.md) show what a row looks like.

| Date | Topic | The AI advised | I decided | My reason | Outcome |
|---|---|---|---|---|---|
| | | | | | |

## Rules

1. Record the row on the day of the decision. If your AI tool can write to a file, let it record the row in the same reply.
2. The AI may challenge your decision once, in one line. Then it follows the decision and does not reopen it.
3. Add the outcome when it is known.
4. Check a row that is still open after 7 days against your records, and fill in the outcome in one line. "Unknown" is a valid outcome.
5. No patient data, no personal data about colleagues and no confidential company figures in the log. Keep the log where your company allows such notes.

## An instruction for your AI tool

You can paste this text into the standing instructions of your AI tool. I use my own version of it with Claude, and other tools are untested.

> When I decide against your recommendation, challenge me once, in one line, with the strongest fact against my decision. Then follow my decision and do not reopen it. Record the decision in my overrule log in the same reply, with the date, the topic, your advice, my decision, my reason if I gave one, and "open" as the outcome.

## How to read the log

Sort the rows into 4 classes.

| Class | Meaning |
|---|---|
| Your call held | The outcome supports your decision |
| The advice held | The outcome supports the AI's advice |
| Not visible | The record does not show which view held |
| Open | No outcome yet |

The log holds only the decisions you took against the advice. It does not show how often you followed it, so it cannot tell you how often the AI is right overall. My own numbers, and what they do not show, are in the [case study](../case-study/).

## In a team

This log is for one person. In a team, a disagreement between the AI and an expert needs an agreed way to settle it, and a log alone does not give you that.
