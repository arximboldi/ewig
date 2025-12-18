# Adversarial Escape Sequences in Terminal Editors

This document describes security considerations for terminal escape sequence handling in ewig and similar ncurses-based editors.

## Background

Terminal escape sequences (ANSI/VT100) control cursor movement, colors, and terminal state. When processing untrusted input, these sequences can be weaponized for:

1. **Terminal injection attacks** - Malicious sequences embedded in files
2. **Screen manipulation** - Overwriting visible content to mislead users
3. **State corruption** - Breaking terminal state requiring reset

## Relevant Attack Vectors

### 1. OSC (Operating System Command) Sequences

```
ESC ] Ps ; Pt ST
```

Can set window titles, clipboard content, or trigger terminal-specific behaviors.

### 2. CSI (Control Sequence Introducer) Sequences

```
ESC [ Ps... final_byte
```

Cursor movement, scrolling regions, and display modes can confuse ncurses state.

### 3. DCS (Device Control String) Sequences

```
ESC P ... ST
```

Application-specific data that some terminals interpret dangerously.

## Mitigation Strategies for ewig

Given ewig's immutable data structure architecture, escape sequence filtering can be implemented as a pure transformation:

```cpp
// Conceptual filter - strip or escape control sequences
auto sanitize_input(immer::flex_vector<char> input) -> immer::flex_vector<char>;
```

### Recommendations

1. **Filter on file load** - Sanitize content before it enters the buffer
2. **Display-time escaping** - Render control characters as visible representations (e.g., `^[` for ESC)
3. **Paste filtering** - Bracketed paste mode + sequence stripping
4. **Configurable strictness** - Allow advanced users to view raw sequences

## References

- [Terminal Escape Injection (CWE-150)](https://cwe.mitre.org/data/definitions/150.html)
- [ANSI Escape Code](https://en.wikipedia.org/wiki/ANSI_escape_code)
- [ncurses and Security](https://invisible-island.net/ncurses/ncurses.faq.html)

## Status

This document is a starting point for discussion. Implementation would require careful consideration of ewig's functional architecture and user experience trade-offs.
