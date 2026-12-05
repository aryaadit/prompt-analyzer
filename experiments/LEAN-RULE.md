# How the lean prompts were written

Written December 5, 2026, after the five original prompts were frozen. One rule, applied the same way to every task,
so the deck can say exactly what "lean" means.

**Keep** everything that changes what a correct output is:

- the deliverables and their file names
- the input file and folder names
- constraints on the output: length, format, sections, tables, "under one page", "one file"
- limits on behaviour that change the result: "do not invent", "only use these files", "no external libraries"
- any fact the agent needs that is not in the files

**Cut** everything else:

- greetings, thanks, and "can you" or "please" phrasing
- background the files already state (for example, who the person is when the CV says it)
- effort words that ask the agent to try harder rather than to produce something: "carefully", "go through all of
  them", "double-check", "take a careful look"
- adjectives that praise quality but name nothing anyone could check ("clean and modern")
- reasons for a request ("so my manager can read it quickly")
- repeats of a requirement already stated

Then write what is left as short imperative sentences. Do not add anything that is not in the original.

If a lean prompt loses on quality, the cut that caused it is a finding. Note it in the assessment.
