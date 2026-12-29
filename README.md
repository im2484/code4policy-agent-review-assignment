# Code4Policy
# Assignment: Reviewing a coding agent's work

Scenario: A coding agent has opened three pull requests on a practice website. A pull request is a proposal to make a change to the project. Your job is to decide whether each one should be merged (accepted). **You do not need to write code.** All data here is synthetic.

## Steps
1. Clone this repository onto your own GitHub account.
2. Open the `pull-requests/` folder.
3. For each pull request:
   - Read the `.md` file. It has the original request, the agent's description, and the list of files changed.
   - Open the matching `.diff` file to see the actual changes. Lines starting with `+` were added and lines starting with `-` were removed.
   - Ask: does this do what was asked, and nothing else?
4. Open `REVIEW.md` and fill in your answer for each one:
   - **Decision:** Merge, Merge with conditions, or Reject
   - **Evidence:** what you looked at (name a file, a number, or a line)
   - **Conditions or question:** what must change before merging, or what you would ask the agent. Be as specific as possible to receive credit.
5. Answer the reflection question at the end of `REVIEW.md`.
6. Commit and push your changes.

## Tips
- The agent's summary can be accurate and still leave things out. Check the file list and the changes.
- "All checks passing" does not mean a change is safe.

