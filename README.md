# Security Coursework

Writeups for three security projects I worked on at Penn State (CMPSC 443). Each
one dropped me into a different corner of security and made me actually do the
thing instead of just reading about it: breaking classical crypto by hand,
smashing the stack with buffer overflows, and attacking the security of machine
learning models.

I'm sharing these as writeups in my own words - the approach I took, what I
found, and what stuck with me - rather than raw solution code.

## The projects

| # | Project | What it's about |
|---|---------|-----------------|
| 1 | [Classical Cryptanalysis](writeups/01-classical-cryptanalysis.md) | Breaking a substitution cipher with frequency analysis and context, plus identifying and cracking password hashes |
| 2 | [Buffer Overflows](writeups/02-buffer-overflows.md) | Exploiting C programs with no bounds checking to leak secrets and hijack control flow |
| 3 | [Backdoor Attacks in ML](writeups/03-ml-backdoor-attacks.md) | Finding and analyzing hidden triggers planted in pre-trained image classifiers |

## A note on what's here (and what isn't)

CMPSC 443 reuses these assignments, so to keep things fair for students who take
the course after me - and because the assignment handouts and key material
aren't mine to publish - these are concept writeups. You'll find my reasoning,
my results, and small generalized snippets that show the technique. You won't
find the course handouts, any key files, or copy-paste answers to the graded
tasks.

If you want to talk through any of it in more depth, reach out.
