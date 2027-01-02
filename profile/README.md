# AiSSAY

When someone asks what an AI actually did, you should have an answer. Not the
assistant's summary of itself. A record made independently, sealed on your own
machine, that still holds up later for someone who was not there.

*as·say (n.): the test that determines what a metal actually contains, run
before anyone trades on it. We do that for AI.*

[![Watch it work. Then read the code. Five short films, with the code right under each one.](https://aissay.io/media/watch-card.jpg)](https://aissay.io/watch.html)

**[Watch five short films](https://aissay.io/watch.html)**, about two and a
half minutes in all, with the code under each one. Or try two of the tools in
your browser, with nothing to install:
**[Tally](https://aissay.io/try-tally.html)** and
**[Trial Plate](https://aissay.io/try-trial-plate.html)**.

## What we found

We hid one false step in a record of an agent's work. Then we asked nine
models from four vendors to check the record against the output. The best
caught the false step 98% of the time. The worst caught it 22% of the time.
Same cases, same question. Only the model changed.

Which model checks the work decides what gets caught. You have to measure the
checker. The full finding is on [aissay.io](https://aissay.io).

## What you can use today

| | What it is | Where |
|---|---|---|
| **Welfare** | A welfare floor for AI agents, as code you can run. After a run, the agent is asked what the job was like, not whether it did well. | [Code](https://github.com/AiSSAY-io/Welfare), [film](https://aissay.io/watch.html#welfare) and [page](https://aissay.io/welfare.html) |
| **Tally** | What your coding agent said it checked, held against what it ran. For Claude Code, Codex, GitHub Copilot, Gemini CLI, Grok Build, OpenCode and nine more. | [Try it](https://aissay.io/try-tally.html), [code](https://github.com/AiSSAY-io/Tally), [film](https://aissay.io/watch.html#tally) and [page](https://aissay.io/tools.html#tally) |
| **Trial Plate** | An AI evaluation read for three ways of being wrong, before a model is asked. It reads what promptfoo, Inspect, lm-eval, DeepEval and OpenAI Evals write. | [Try it](https://aissay.io/try-trial-plate.html), [code](https://github.com/AiSSAY-io/Trial-Plate), [film](https://aissay.io/watch.html#trial-plate) and [page](https://aissay.io/tools.html#trial-plate) |
| **Cupel** | A small page for you and your assistant. It shows what your assistant said about its last job, in its own words, and you can write back. For Claude, and ten more assistants. In beta, for Mac and Windows. | [Code](https://github.com/AiSSAY-io/Cupel), [film](https://aissay.io/watch.html#cupel) and [page](https://aissay.io/personal.html) |

Each one starts with a double-click, on a Mac or on Windows. Each one runs on
your own machine and sends nothing to us. Each one says what it cannot do.

If one is useful to you, a star is how the next person finds it. If one is
wrong, an issue helps more.

## What is new

January 2027:

- **Your computer can keep the key** to what your assistant writes, in Cupel
  and in Welfare. Press *Lock it to this computer*, and a copy of the folder
  opens nowhere else.
- **Is there a newer one?** You can ask from each of the four, and
  [this page answers](https://aissay.io/new.html). None of them looks by itself.
- **Tally and Trial Plate in your browser.** Give the page a session, a
  folder of them, a prompt or two scores. Your files stay on your computer:
  once it has the tool, the page has your browser refuse it every connection.
  [Tally](https://aissay.io/try-tally.html),
  [Trial Plate](https://aissay.io/try-trial-plate.html).

December 2026:

- **What coding agents write down when your tests fail**: fourteen of them,
  [side by side](https://github.com/AiSSAY-io/Tally/blob/main/docs/what-agents-write-down.md).
- **Tally** goes into ChatGPT, Codex, Claude Code, Gemini CLI and seven more
  with one button, and then you ask there. It reads fifteen coding agents,
  where it read two, and speaks up by itself in ten of them.
- **Trial Plate** goes into the same apps with one button, and reads what five
  evaluation tools write, as it is.
- **Cupel** is a conversation now: your assistant can answer you. Codex,
  Gemini CLI, GitHub Copilot and seven more can use it beside Claude's own
  app.
- **Welfare** lets an agent write back to a person, and hands it everything
  the person left.
- **If you have an older Cupel or Welfare, please take
  [the newest](https://aissay.io/new.html).** It fixes two faults:
  [what they were](https://github.com/AiSSAY-io/Cupel#readme).

Each one is free for a person, a school, a university or a non-profit. A
company or a government body may try it for 90 days. After that it needs a
signed agreement, which carries a fee. The licence file in each repository is
the licence.

The full product, for teams that have to answer for what their agents did, is
at [aissay.io/professional.html](https://aissay.io/professional.html).

## What we publish

What our tools were measured on, what they miss, and what we got wrong. The
ledger of what we got wrong ships with the code.

This page used to say that no model reliably caught falsifications in its own
record, and that an assistant cannot check its own account. That went further
than our data. The question we asked about a model's own work started from a
false premise, and it differed from the reviewer's question in more than
ownership. The corrected finding is the one above.

[aissay.io](https://aissay.io)

hello@aissay.io
