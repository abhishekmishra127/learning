# 07. AI-Assisted Development
 
Priority: medium-high, and ongoing from day one. This isn't a phase, it's a habit.
 
## Why it matters
 
AI coding tools are now near-universal. Speed with them is table stakes. Judgment about their output is the differentiator, and interviewers increasingly probe it. Engineers who accept output without checking it are a liability.
 
## What to learn
 
### Working fast with an agentic coding tool
- [ ] Give it good context: project conventions, architecture notes, how to run tests
- [ ] Break work into small, verifiable tasks instead of one giant prompt
- [ ] Ask for a plan first on anything non-trivial, and review the plan
- [ ] Have it write tests alongside code, and run them
- [ ] Know when to stop prompting and just write the code yourself
 
### Reviewing output critically
- [ ] Check assumptions: did it invent an API, a function or a column that doesn't exist?
- [ ] Look for security holes: missing auth checks, unvalidated input, secrets in code
- [ ] Look for performance traps: N+1 queries, unbounded loops, missing indexes
- [ ] Look for over-engineering: unnecessary abstractions, dead code, duplicated logic
- [ ] Check edge cases and error paths, not just the happy path
- [ ] Read every diff before merging. If you can't explain it, don't ship it.
 
### Verification habits
- [ ] Tests must pass for a reason you understand
- [ ] Reproduce a bug before asking the AI to fix it, then confirm the repro now passes
- [ ] Keep a short log of mistakes the AI made and the pattern behind each one
 
## Practice
 
- [ ] Take an AI-generated pull request (your own) and write a real code review of it
- [ ] Deliberately give the AI an ambiguous task and note where it guessed wrong
- [ ] Time yourself: feature with AI vs without, and note where AI helped vs slowed you down
 
## Apply it to the project
 
- [ ] Add a short project notes file describing architecture, conventions and commands for any AI tool to use
- [ ] Keep a "caught in review" list (target 10+ real examples by week 12)
- [ ] Use those examples as your interview stories
 
## Interview questions to be able to answer
 
1. How do you verify AI-generated code before merging?
2. Tell me about a time AI produced something subtly wrong. How did you catch it?
3. What kinds of tasks do you not delegate to AI, and why?
4. How has AI changed how you plan work?
 
## Done when
 
You have concrete stories of bugs you caught in AI output, and you can describe your review process in under two minutes.
 
