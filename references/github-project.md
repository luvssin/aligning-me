# Workflow for Explaining Code Repositories

## Determine What the Material Can Establish

Use the version or local modifications specified by the user as the basis for the explanation. Check which version the usage, implementation, and tests each correspond to. Project documentation can establish the project's stated purpose. A test assertion specifies the conditions for passing that check. An execution record shows the result of a particular run. When illustrating behavior with hypothetical inputs or outputs, label them as hypothetical. When excerpting or adapting source code, indicate what was omitted or changed.

## Choose a Reading Path Based on the Question

**When explaining a project's purpose, use a call from the repository to show how the project solves a problem for its user.** Explain what the user supplies to the project, what they receive, and how the result meets their need. If the user also wants to understand the implementation, follow that call to trace how the result is produced.

**When explaining code structure, start at the entry point for the feature in question and trace the responsibilities of the parts involved.** Explain which parts call which others and what data they pass. When giving a file or function name, explain what the reader should look there to understand. If multiple entry points are relevant, distinguish the conditions under which each is called.

**When explaining a feature's implementation, select code that accounts for the behavior in question.** If the question is where a value comes from, trace it to where it is produced. If the question is what determines an outcome, explain the conditions that govern it and their effects. Work through the code with the input, distinguishing a path this run could take from the steps the program must execute under the given conditions.

**When explaining a design choice, distinguish the effects of an approach from the author's reasons for choosing it.** Compare the effects and costs of the approaches under the conditions in which they are used. Support any reason attributed to the author with a design note, discussion, or commit record that sheds light on the decision.
