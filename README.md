# AICodeForge

> AI-powered code forge: Craft quality code through AI collaboration and review

## Overview

AICodeForge is a tool that helps you forge high-quality code through AI collaboration. It combines specification refinement, AI-powered code generation, and multi-AI review processes to create better software faster.

## Core Features

### Phase 1: Specification Management
- Extract and formalize specifications from conversations with Claude Code
- Automatically infer required technical components (libraries, MCP servers, implementation approaches)
- Reference `.clinerules` for project-wide standards
- Persist specifications as structured markdown files

### Phase 2+: AI Collaborative Review (Future)
- **Multi-AI Review**: Claude implements, ChatGPT reviews, human decides
- **PR-style UI**: Visual diff with inline comments for better code review
- **Iterative Refinement**: Automatic fixes based on review feedback
- **Test-Driven Quality**: Tests as the final arbiter of code quality

## Philosophy

- **Speed matters**: AI can make development 10x faster
- **Tests are the only guarantee**: Not human review, not AI promises - just passing tests
- **UX first**: Code review should be intuitive and visual
- **Humans in the loop**: AI collaborates, humans decide

## Project Status

🚧 **Currently**: Specification phase - building the tool to build the tools

See [specs/AICodeForge.md](specs/AICodeForge.md) for detailed specifications.

## Tech Stack

- **Language**: C# (.NET 8)
- **UI**: Blazor Hybrid (.NET MAUI)
- **Target**: Windows (Phase 1), with planned cross-platform support

## License

TBD

---

*This project is itself a demonstration of the AICodeForge philosophy - the spec was created through AI conversation and will be built using the very principles it embodies.*
