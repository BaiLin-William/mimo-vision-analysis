# Contributing to mimo-vision-analysis

Thank you for your interest in contributing! This project is an agentskills.io compatible skill for image analysis, and contributions of all kinds are welcome.

## Ways to Contribute

### Report Issues

If you find a bug or have a feature request, please open an issue with:

- A clear title and description
- Steps to reproduce (for bugs)
- Your environment (OS, Claude Code version, MiMo API region)

### Submit Changes

1. Fork the repository
2. Create a branch from `main`:
   ```bash
   git checkout -b feature/my-improvement
   ```
3. Make your changes to the skill files
4. Test the skill by loading it in Claude Code and trying a few image analysis scenarios
5. Commit with a clear message describing what changed and why
6. Open a pull request

### Add New Analysis Modes

To add a new mode:

1. Add a row to the **Analysis Modes** table in `SKILL.md`
2. Add a trigger rule to the **Auto-select mode** table in Step 1
3. Add a prompt template in the **Mode-Specific Prompts** section
4. Add an output format template in Step 4
5. Update the `README.md` modes table and examples

### Improve Prompts

Each mode uses a specific prompt sent to the MiMo API. If you find that a prompt produces better results for a certain use case, please open a PR with:
- The original prompt
- Your improved prompt
- Example outputs showing the improvement

## Style Guidelines

- Keep `SKILL.md` under 500 lines
- Use imperative form in instructions
- Explain the **why** behind instructions, not just the **what**
- Keep environment variable names consistent with existing conventions
- Do not hardcode API keys, URLs, or any credentials

## Code of Conduct

Be respectful and constructive. We're all here to make image analysis in Claude Code better.

## Questions?

Open an issue with the `question` label if you need help.
