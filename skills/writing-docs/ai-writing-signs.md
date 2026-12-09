# Signs of AI writing

Text that a language model wrote often shows the patterns below. Each one costs the reader time or trust, whoever wrote it. Before you finish a document, a comment or a pull request, look for each sign and fix the sentence. A sign is a reason to look again, not proof: careful people use some of these too.

This list follows the categories of Wikipedia's [Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing), rewritten in our own words for documentation, code and pull requests. Items that only make sense on Wikipedia (wiki markup, draft templates, edit summaries, talk pages) are left out.

## References that do not exist

These do the most harm, because a reader acts on them. Check each one against the repository before you finish. If you can't confirm one, remove it and tell the person.

- **Links, paths and names that aren't there.** A file, function, setting, command, flag or decision record that the repository doesn't have. Example: "see ADR-012" when the decision records stop at 005.
- **A reference to the wrong thing.** The target exists but says something else. Example: a link to the backup guide for a claim about the import format.
- **Tracking parameters in links.** Parameters that a chatbot added to a URL. Example: `?utm_source=chatgpt.com`. Remove them.

## Content and tone

- **Claims of significance.** The text says something matters instead of saying what it does. Example: "The importer serves as a cornerstone of the platform" for "The importer reads donors' spreadsheets."
- **Claims of influence or commitment.** The text says a choice reflects values or shapes a field. Example: "stored in grams, reflecting the team's dedication to precision".
- **Emphasis on attention.** The text says something is widely used or well documented, and not what that coverage says. Example: "a popular, well-supported library".
- **Analysis tacked on with "-ing".** A clause at the end of a sentence interprets what came before. Example: "The job runs nightly, highlighting the importance of fresh data."
- **Vague connection.** The text says two things are related without saying how. Example: "Sync is closely tied to the export." Say which one reads what.
- **Vague attribution.** An opinion is given to unnamed people, or made to sound universal. Example: "Experts agree that this is best practice."
- **Promotional words.** Words that sell rather than describe. Example: "a powerful, seamless tool".
- **Notes to the reader.** A sentence that announces the next one. Example: "It's important to note that weights are in grams." Write "Weights are in grams."
- **Hedging about sources.** A disclaimer that information is scarce or might be incomplete, with no specific gap named. Example: "Details about this module are not widely documented."
- **Stock sections.** A section that exists because documents often have one, not because the reader needs it. Example: "Key features", or "Challenges and future directions" that says the project faces challenges and will evolve.
- **Section summaries.** An opening that lists what the section will say, or a closing that repeats it. Example: "In summary, the importer is a flexible tool that…"

## Language

- **AI vocabulary.** Clusters of words that models overuse: delve, leverage, robust, seamless, crucial, pivotal, comprehensive, foster, showcase, underscore, highlight (for importance), intricate, landscape, realm, ensure, enhance, streamline, empower, testament. One is fine. Several in a paragraph are a sign.
- **Avoiding "is" and "has".** A grander verb where "is" or "has" would do. Example: "The folder serves as the home of the parsers" for "The folder holds the parsers."
- **Negative parallels.** A contrast with something nobody claimed. Example: "Not just a parser, but a complete pipeline", or "Y rather than X" where X was never on the table.
- **"No X. No Y. Just Z."** Clipped fragments for effect. Example: "No config. No setup. Just run it."
- **Rule of three.** Items grouped in threes by habit, not because there are three. Example: "fast, flexible and reliable".
- **Synonyms for variety.** One thing called by several names so the text doesn't repeat itself. Example: "the importer", then "the ingestion tool", then "the pipeline". Use one word for one thing.
- **False ranges.** "From X to Y" where X and Y aren't the ends of anything. Example: "from small fixes to major features".

## Formatting

- **Bold everywhere.** Bold on phrases that aren't warnings or terms being defined.
- **Bold labels in place of sentences.** A list item is a bold label, a colon and a fragment. Example: "**Seamless ingestion:** reads spreadsheets". Write a full sentence instead. A bold first phrase followed by full sentences is fine: "**One idea per sentence.** If a sentence needs a semicolon, split it."
- **Emoji** in headings, lists or commit messages.
- **Dashes as all-purpose punctuation.** Many long dashes where a full stop, comma or brackets would do.
- **Curly quotes and apostrophes** in a project that uses straight ones, especially in code, commands and examples.
- **Title Case Headings.** Use sentence case: "Module overview", not "Module Overview".
- **Markup the target doesn't render.** Markdown in a plain-text commit message, or Markdown headings in a docstring that is rendered as reStructuredText.

## Chatbot leftovers

- **Closers and offers.** Example: "I hope this helps! Let me know if you'd like me to expand any section."
- **Knowledge-cutoff disclaimers.** Example: "As of my last update…"
- **Refusal boilerplate.** Example: "As an AI language model, I can't…"
- **Placeholders left in.** Text meant to be filled in. Example: "[Insert date]", `your-project-name`, a link to `example.com`.
- **Cut-off text.** A sentence or list that stops in the middle.

## Consistency

- **Sudden style shift.** One section reads differently from the rest of the file: another voice, other terms, other formatting.
- **The wrong spelling variant.** Follow the project's spelling. Example: "organized" in a project that writes "organised".
