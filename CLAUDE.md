# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Global Configuration Reference
**⚠️ IMPORTANT**: This project follows global standards defined in `~/.claude/CLAUDE.md`
- **Global Standards**: See `~/.claude/DOCUMENTATION_STANDARDS.md` for MCP servers, development workflows, and tool configurations
- **Project Directory**: This is part of `~/git/` projects-only directory structure

## Project Overview

**cidrly.wiki** - GitHub Wiki clone for the cidrly project.

This is an automatically cloned GitHub Wiki repository. The main project is at `../cidrly/`.

### Structure

- Contains markdown documentation files
- Managed through GitHub's wiki interface
- Local clone for offline editing

## ⚠️ CRITICAL: Documentation Standards & AI Attribution Policy

**MANDATORY**: All documentation must follow the standards defined in `~/.claude/DOCUMENTATION_STANDARDS.md`

### Zero AI Attribution Policy

**ZERO TOLERANCE - Applies to this project:**
- ❌ NEVER add "Generated with Claude Code" to commit messages
- ❌ NEVER add "Co-Authored-By: Claude" to commit messages
- ❌ NEVER add 🤖 emoji to commit messages
- ❌ NEVER add Claude/Anthropic references to source files or documentation

**Violation of this policy requires immediate git history rewrite.**

### Documentation Writing Standards

All documentation must be:
- **Factual**: State what it does, not how good it is
- **Concise**: Remove redundancy and marketing language
- **Specific**: No forbidden qualifiers (robust, powerful, comprehensive, easy, etc.)
- **Imperative**: Use command voice, avoid "we"

**Forbidden qualifiers include**: professional, robust, powerful, comprehensive, easy, simple, intuitive, smart, best, most, ultimate, perfect, enhanced, improved, better, modern, advanced, cutting-edge, revolutionary, innovative, seamless, elegant

**See `~/.claude/DOCUMENTATION_STANDARDS.md` for complete guidelines, examples, and pre-publish checklist.**

### License Requirement

This project uses **CC BY-NC-SA 4.0** (Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International). See LICENSE.md for details.

### CLAUDE.md in .gitignore

CLAUDE.md is in `.gitignore` - this file is a local development tool and not version-controlled.
