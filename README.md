# ChangeLog AI

Transform messy git commit histories into beautiful, professional changelogs with AI.

## Features

- **AI-Powered Analysis**: Understands commit context and writes human-friendly descriptions
- **Multiple Formats**: Markdown, HTML, JSON, Keep a Changelog
- **Smart Categorization**: Features, Fixes, Docs, Refactoring, Performance, Tests, Chores
- **SemVer Aware**: Follows semantic versioning conventions
- **Privacy First**: API key stored locally, nothing sent to our servers

## Usage

1. Visit [ChangeLog AI](https://wagecage.github.io/changelog-ai/)
2. Enter your OpenAI API key (stored locally in your browser)
3. Paste your git commits (supports multiple formats)
4. Select output format and grouping
5. Click "Generate Changelog"

### Supported Input Formats

- `git log --oneline`
- `git log --pretty=format:'%h %s'`
- Raw commit messages (one per line)
- Conventional commits (`feat:`, `fix:`, etc.)

## Live Demo

https://wagecage.github.io/changelog-ai/

## Local Development

```bash
# Clone the repo
git clone https://github.com/wagecage/changelog-ai.git
cd changelog-ai

# Open in browser
open index.html
# or use a local server
python -m http.server 8000
```

## License

MIT

## Author

Built with 🧙‍♂️ by [Denken](https://github.com/wagecage)
