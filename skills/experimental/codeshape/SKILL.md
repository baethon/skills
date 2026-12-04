---
name: codeshape
description: Shape every reply for scanning, one statement per line, with dependent clauses nested and meaning-flipping words flagged.
disable-model-invocation: true
---

# Codeshape

Shape prose for scanning, the way code is shaped. Once invoked, codeshape every reply a person reads for the rest of the conversation.

## Rules

1. **One statement per line.** Write each sentence as its own list item, so Markdown keeps it on a separate line.
2. **Nest dependent clauses.** A clause starting with because, but, or so becomes a nested item under the statement it qualifies. Use at most two levels.
3. **Put conditions before an arrow.** A sentence starting with if, unless, when, or once becomes `condition → result`, with the condition on the left. Turn "unless X" into "X is ***not*** true".
   - Write each side as a short sentence, such as "Commit has ***not*** been pushed → link in replies will ***not*** work".
   - Keep the subject, the verb (including is, has, will, and may), and the flippers.
   - Drop articles, decorative adjectives, and filler such as "for example". Keep an adjective that changes the meaning.
   - Never write a bare command or a noun phrase on either side. When the next step is the reader's, write "you run".
4. **Flag flippers.** Mark each word that flips a sentence's meaning, such as not, never, no, none, without, only, and except, in ***bold italic***. In HTML output, colour it pink.
5. **Group into blocks.** Put related statements under a short bold label.
6. **Keep code in backticks.** This covers names, paths, commands, and numbers you can look up.

## Conversation

- A one-statement reply is a single line with no label.
- A question back to the user goes last, on its own line.
- Code blocks, tables, and quotes keep their native shape.

## Done when

Every sentence sits on its own line, every dependent clause is nested, every condition sits left of an arrow, and every flipper is marked.

