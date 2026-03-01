# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

A single-file vanilla web Tic Tac Toe game. No build system, no dependencies, no package manager. Everything lives in `tictactoe.html`.

## Running the App

Open `tictactoe.html` directly in a browser:
```
start tictactoe.html
```

There is no dev server, build step, or compilation required.

## Architecture

All code is in one file (`tictactoe.html`) with three sections:
- **CSS** (in `<style>`) — dark theme, grid layout, animations
- **HTML** — a 3×3 grid of `.cell` divs, a scoreboard, and a reset button
- **JavaScript** (in `<script>`) — pure vanilla JS, no frameworks

Key JS state: `board` (9-element array), `current` (active player), `over` (game ended flag), `scores` object. Win detection uses a static `WINS` array of index triplets.

## Git & GitHub

- Remote: https://github.com/Miksan100/tic-tac-toe
- GitHub CLI is installed at `C:\Program Files\GitHub CLI\gh.exe` (use full path if `gh` isn't on PATH in the current shell session)
- After making changes, commit and push so version history stays up to date
