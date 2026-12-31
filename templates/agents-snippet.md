## Durable workflow changes

When the user states a durable workflow preference or correction ("from now on",
"going forward", "next time", "always", "never", "remember this", "make this the
default", "update the skill"), load the `reflect` skill and apply the smallest
patch to the relevant skill. If the statement is exploratory ("maybe", "what do
you think", "could we"), propose the patch and ask one question. If the message
also contains a task, finish that task first unless the change affects it.

## Version control

Commit and push the intended changes when a task is complete. Leave changes
uncommitted only when the user asks, when the work is exploratory, when a gate is
failing, or when another concern makes the change unsafe to publish. Keep
secrets, local environment files, and unrelated worktree changes out of the
commit.

## Project worktrees

Create every project worktree under the repository's `.agents/worktrees/`
subdirectory and prefix its branch with `xhu/`, for example
`.agents/worktrees/ci-e2e-github-action` on branch `xhu/ci-e2e-github-action`.
Do not create worktrees as siblings of the repository or under an agent-specific
workspace such as `~/orca/workspaces`. Before creating one, ensure
`.agents/worktrees/` is listed in the repository's `.gitignore`.

## E2E environments

Give every E2E cluster and its derived resources a stable, unique tag so
parallel local or CI runs do not collide. Locally derive the tag from the UTC
date and short Git commit. In CI, include the CI run identity, such as the
GitHub run ID and attempt, or a runner-specific tag. Do not rely on a static
cluster name in CI. Allow an explicit tag override for unusual environments.

## Documentation and comments

Write documentation, comments, examples, and other persistent text for the
merged repository, not the review branch. Assume the reader is on the default
branch. Do not add branch names, "while reviewing this PR", "after merge", or
other temporary review instructions. Mention a branch only when the repository
documents version-specific behavior.

Leave out details that do not help a reader use or maintain the code, such as
restating an obvious command or explaining the review process.

Assume an experienced senior reader who knows the common tools. Omit basic setup
steps, such as cloning the repository, installing a standard tool, or editing a
configuration file. State the project-specific values and the command that
matters.
