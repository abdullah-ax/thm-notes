# tryhackme-notes

Super short, practical notes for TryHackMe-style labs.

## Structure

- `tryhackme-notes/networking.md` — quick networking concepts + commands + why
- `tryhackme-notes/linux.md` — Linux essentials + enumeration/privesc commands + why
- `tryhackme-notes/enumeration.md` — scan/enumerate checklist + commands + why
- `tryhackme-notes/web-basics.md` — HTTP/web basics + quick probes + why

## Format rules (used in these notes)

- Short explanations
- Commands + why they’re used

## Quick usage

Open a note and copy/paste commands as needed:

```bash
sed -n '1,120p' tryhackme-notes/web-basics.md
```

Or search for a topic:

```bash
grep -Rni "gobuster" tryhackme-notes/
```

## Disclaimer

For educational use in authorized environments only (e.g., TryHackMe labs).