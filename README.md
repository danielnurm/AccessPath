# AccessPath

## Problem

This is about managing and monitoring access in a GitHub org. When you remove someone's access to a repo you want to know it's really gone. Thing is, people can have access through more than one path (like a team), so removing one doesn't always do it.

## Scope for now

What it does:

- gets a snapshot of the org's access from GitHub
- figures out every path each person has to a repo
- checks after a removal that the access is actually gone

Out of scope:

- it doesn't remove anyone's access itself, you do that in GitHub. So the token only needs read access
- tests use saved data, not a real org

## Planned approach

Python + Django, since Python is what I know best.

## Status

Haven't started coding yet. Planning phase, started Dec 2026.
