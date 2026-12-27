# Contributing to SentinelFlow

Thank you for your interest in contributing to SentinelFlow. We welcome
developers, students, cybersecurity enthusiasts, and researchers.

See [README.md](README.md) for the project status and an overview of planned
work.

## Contribution Areas

- Network traffic monitoring and analysis
- Machine-learning-based intrusion detection
- Explainable AI
- Backend and frontend development
- Testing and documentation

## Selecting an Issue

1. Review the [open issues](https://github.com/codewithsinchana/SentinelFlow/issues)
   and existing discussions.
2. Check whether an issue is assigned or actively being discussed before
   starting work.
3. For a substantial or disruptive change, discuss the approach on the issue
   before implementation.

For substantial work without an existing issue, consider opening one to
discuss the proposal.

## Fork, Clone, and Branch

1. Fork [the SentinelFlow repository](https://github.com/codewithsinchana/SentinelFlow)
   on GitHub.
2. Clone your fork:

   ```sh
   git clone https://github.com/<your-username>/SentinelFlow.git
   cd SentinelFlow
   ```

3. Add the original repository as `upstream`, then fetch its latest `main`
   branch:

   ```sh
   git remote add upstream https://github.com/codewithsinchana/SentinelFlow.git
   git fetch upstream
   git switch main
   git merge upstream/main
   ```

4. Create a dedicated branch from `main`. For example:

   ```sh
   git switch -c docs/improve-readme
   ```

   Use branch names that describe the change, such as `docs/...`, `fix/...`,
   or `feature/...`; these are examples, not additional naming requirements.

## Make and Validate Changes

- Keep changes focused and follow conventions already present in the
  repository.
- Review `git status --short` and `git diff` before committing.
- For documentation, preserve the project's original technical meaning and
  clearly distinguish planned or proposed functionality from implementation.
- Add or update tests for code contributions when test infrastructure exists.
- Check Markdown headings, code fences, links, and local paths before
  submitting documentation.
- Use clear commit messages following existing conventions. The repository
  currently shows `Add: describe your contribution` as an example:

  ```sh
  git commit -m "Add: clarify project setup status"
  ```

## Push and Open a Pull Request

1. Push the branch to your fork:

   ```sh
   git push -u origin docs/improve-readme
   ```

2. Open a pull request from the fork branch to the original repository's
   default branch, `main`.
3. Explain the purpose and scope of the change, describe validation performed,
   and link the related issue with a closing keyword such as `Closes #123`.
4. Respond to review feedback by updating the same branch and pull request.

## Security and Privacy

- Never commit passwords, API keys, tokens, or other secrets.
- Do not upload private network traffic or sensitive packet captures.
- Do not submit real malicious payloads or unauthorized attack traffic.
- Process only authorized network traffic and validate uploaded PCAP files.
- Use legally accessible datasets, document their sources and licenses, and
  avoid committing large datasets directly to GitHub.

## AI-Assisted Contributions

SentinelFlow permits responsible AI-assisted contributions. AI tools may help
with understanding code or documentation, debugging, implementation
suggestions, tests, and documentation.

Contributors must understand the code they submit and review and test their
own changes. AI-generated code must not introduce security vulnerabilities or
licensing violations. Contributors should disclose substantial AI assistance
when submitting a PR. Contributors remain responsible for the correctness and
originality of each contribution. AI tools should support learning and
development, not replace genuine technical understanding.

## AI Contribution Policy

SentinelFlow permits responsible AI-assisted contributions.

Contributors may use AI tools for:
- Understanding code and documentation.
- Debugging and troubleshooting.
- Generating implementation suggestions.
- Improving tests and documentation.

Requirements:
- Contributors must understand the code they submit.
- All submitted code must be reviewed and tested by the contributor.
- AI-generated code must not introduce security vulnerabilities or licensing violations.
- Contributors should disclose substantial AI assistance when submitting a PR.
- Contributors remain responsible for the correctness and originality of their contributions.

AI tools should support learning and development, not replace genuine technical understanding.

## Code of Conduct

Be respectful, inclusive, collaborative, and supportive of all contributors.
