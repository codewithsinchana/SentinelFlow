# Contributing to SentinelFlow

Thank you for your interest in contributing to SentinelFlow. We welcome
developers, students, cybersecurity enthusiasts, and researchers. The project
is in its planning stage; application setup and test commands are not yet
available.

## Recommended workflow

### Find an issue

1. Review the [open issues](https://github.com/codewithsinchana/SentinelFlow/issues)
   and existing discussions before starting.
2. Check whether an issue is already assigned or someone is actively working
   on it. If so, leave a comment before beginning to avoid duplicate work.
3. For a substantial or potentially disruptive change, discuss the approach
   on the related issue before implementation.

For substantial changes without an existing issue, consider opening an issue
to discuss the approach.

### Set up your fork

1. Fork [the SentinelFlow repository](https://github.com/codewithsinchana/SentinelFlow)
   on GitHub.
2. Clone your fork and enter the repository:

   ```sh
   git clone https://github.com/<your-username>/SentinelFlow.git
   cd SentinelFlow
   ```

3. Add the original repository as `upstream` and update your local `main`
   branch before creating a contribution branch:

   ```sh
   git remote add upstream https://github.com/codewithsinchana/SentinelFlow.git
   git fetch upstream
   git switch main
   git merge upstream/main
   ```

   If the upstream default branch changes, use its current name instead of
   `main`.
4. Create a dedicated branch for your change. For example:

   ```sh
   git switch -c docs/improve-readme
   ```

   Branch names such as `docs/...`, `fix/...`, and `feature/...` make the
   purpose clear; these are examples, not additional naming requirements.

### Make and review your changes

- Keep each contribution focused and follow conventions already present in
  the repository.
- For documentation changes, preserve the project's technical intent and
  distinguish implemented functionality from proposals.
- Add or update tests where appropriate when working on code. No test command
  is currently defined in the repository.
- Before committing, review your changes with `git status --short` and
  `git diff`. Check that only intended files changed and that documentation
  links and commands are accurate.
- Use clear commit messages. The existing example uses an `Add:` prefix; for
  example:

  ```sh
  git commit -m "Add: clarify project setup status"
  ```

### Open a pull request

1. Push your branch to your fork:

   ```sh
   git push -u origin docs/improve-readme
   ```

   Replace the example branch name with your branch.
2. Open a pull request from your fork's branch to the original
   `codewithsinchana/SentinelFlow` repository's default branch (currently
   `main`).
3. Describe what changed and why, include relevant validation details, and
   link the issue with a closing keyword, for example: `Closes #123`.
4. Respond to review feedback by making focused updates on your branch and
   keeping the pull request description current.

## Contribution areas

- Network traffic monitoring and analysis
- Machine-learning-based intrusion detection
- Explainable AI
- Frontend and backend development
- Testing and documentation

## Security and privacy requirements

- Never upload passwords, API keys, or private network traffic.
- Do not submit real malicious payloads or generate unauthorized attack
  traffic. Only capture traffic or actively test systems when you are
  authorized to do so.
- Use legally accessible datasets and document their sources and licenses;
  avoid committing large datasets to the repository.

## Collaboration

Be respectful, inclusive, and constructive in issues, pull requests, and
reviews. Thank you for helping improve SentinelFlow.
