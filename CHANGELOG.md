# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.0.1](https://github.com/ionut-t/tsm/releases/tag/v1.0.1) - 2026-12-03

### Added

- *(cli)* add move-window command to reorder windows ([#15](https://github.com/ionut-t/tsm/pull/15))
- *(workspace)* add command to save a running session  ([#8](https://github.com/ionut-t/tsm/pull/8))
- *(help)* add custom key bindings to command palette ([#7](https://github.com/ionut-t/tsm/pull/7))
- *(help)* add interactive command palette ([#1](https://github.com/ionut-t/tsm/pull/1))
- *(cli)* enhance fzf picker UI for window switching
- *(tmux)* implement environment variable injection via `tmux -e`
- *(cli)* add shell completions command
- *(workspace)* add support for environment variables
- *(workspace)* add workspace management functionality
- *(last-window)* add current-session flag
- *(move_window)* default source window to current if not specified
- *(cli)* add quiet option and enhance new session handling
- *(window)* add command to swap windows within a session
- *(window)* implement window movement across sessions
- *(history)* add window history tracking command to be used as a tmux hook
- *(session)* add command to toggle to last active session
- *(window)* add command to toggle last window
- *(new)* resolve dot path to current directory
- *(cli)* add fzf prompt customisation and kill all sessions
- *(new)* add fzf directory preview and zoxide integration
- *(commands)* add interactive session and window management
- initialise tmux session manager CLI

### Fixed

- *(workspace)* preserve environment variables when saving workspaces ([#17](https://github.com/ionut-t/tsm/pull/17))
- *(cli)* ensure non-zero exit code on failure ([#9](https://github.com/ionut-t/tsm/pull/9))
- *(tmux)* propagate errors from session listing ([#5](https://github.com/ionut-t/tsm/pull/5))
- *(cli)* shell-quote paths in fzf preview commands ([#4](https://github.com/ionut-t/tsm/pull/4))
- *(tmux)* use launching terminal size for new sessions ([#2](https://github.com/ionut-t/tsm/pull/2))
- *(cli)* improve directory preview for new sessions
- *(error-handling)* improve error propagation and robustness
- *(zoxide)* handle query execution errors

### Other

- *(release)* automate versioning with release-plz
- *(deps)* upgrade project dependencies ([#18](https://github.com/ionut-t/tsm/pull/18))
- *(bark)* update workflow and add repository configuration ([#16](https://github.com/ionut-t/tsm/pull/16))
- *(tmux)* rename move_window trait method to send_window ([#14](https://github.com/ionut-t/tsm/pull/14))
- *(cli)* rename move-window command to send-window ([#13](https://github.com/ionut-t/tsm/pull/13))
- *(bark)* optimise workflow triggers and label automation ([#12](https://github.com/ionut-t/tsm/pull/12))
- *(demo)* add automated recording script for README GIF ([#10](https://github.com/ionut-t/tsm/pull/10))
- *(history)* use atomic rename to safely save history file ([#6](https://github.com/ionut-t/tsm/pull/6))
- *(testing)* introduce dependency injection to enable unit tests ([#3](https://github.com/ionut-t/tsm/pull/3))
- add GitHub Actions workflow
- *(fzf)* remove margin and padding options from picker
- *(actions)* add Bark AI workflow for PR automation
- bump application version to 1.0.0
- *(history)* relocate paths module
- *(cli)* decouple commands into dedicated modules
- *(last_window)* filter windows by session before sorting
- *(cli)* cleanup
- *(paths)* centralise history file path resolution
- *(project)* add package metadata and streamline dependencies
- add project README and license
