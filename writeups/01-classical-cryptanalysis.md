# Classical Cryptanalysis

The first project was about breaking things by hand before you're allowed to
trust any of the fancy math. Two parts: crack a substitution cipher with no key,
and figure out how password hashes get identified and cracked.

## Part 1: Breaking a substitution cipher

A substitution cipher just swaps every letter for a different one, consistently.
The catch is the mapping is secret, and there are a lot of possible mappings
(26 factorial, which is a comically large number). You can't brute force that.
So you attack the structure of the language instead.

### Starting with frequency analysis

My first move was frequency analysis. I wrote a short Python script to count how
often each letter, pair of letters (bigrams), and triple (trigrams) showed up in
the ciphertext, then compared that to standard English, where `e` is the most
common letter at about 12.7% and `t` is next at about 9.1%.

```python
from collections import Counter

def letter_freq(ciphertext):
    letters = [c.lower() for c in ciphertext if c.isalpha()]
    total = len(letters)
    counts = Counter(letters)
    return {c: n / total for c, n in counts.most_common()}
```

The idea is simple: the most frequent cipher letter is probably `e`, the next is
probably `t`, and so on. Think of it like fingerprinting - every language leaves
a frequency pattern, and the cipher doesn't hide it.

### Why frequency analysis wasn't enough

Here's the thing nobody tells you up front: it only works on long, normal text.
My ciphertext was short, and the topic was computer security, so it was packed
with words like "hash" and "cipher" that throw off the normal letter
distribution. My top cipher letters didn't cleanly map to `e` and `t`. The
bigrams and trigrams had the same problem - too little text for the patterns to
settle.

### What actually cracked it: context

The real unlock was context, not statistics. A few things gave me free letters:

- One chunk of ciphertext, `BYUEB 443`, had to be the course number `CMPSC 443`.
  That handed me 8 letter mappings instantly.
- A few words appeared in quotes, and since the text was about security, they
  pretty much had to be terms like "hash", "salt", "cipher", and "attack". For
  example `etcf` with my partial mapping read as `sa_t`, which is obviously
  "salt", giving me two more letters.

From there it cascaded. I'd plug the partial mapping back into my script,
re-decode the text, and read the half-finished result like a crossword. Each
recognizable word ("cryptography", "offline", "passwords", "expensive") handed me
a few more letters until the whole message fell out. A couple of letters never
appeared in the ciphertext at all, so I just assigned them last to complete the
alphabet.

The lesson that stuck: **frequency analysis gets you in the door, but context is
what finishes the job.** Knowing something about what the message is *about* is
often worth more than the statistics.

## Part 2: Identifying and cracking hashes

The second part dealt with password hashes - one-way functions that turn a
password into a fixed-length fingerprint. You can't reverse a good hash, so
"cracking" really means guessing inputs until one produces the matching output.

### Identifying the hash by its length

Before cracking anything, you have to know what algorithm you're looking at. The
quickest tell is the digest length, because each algorithm outputs a fixed
number of bits:

- **MD5** - 128 bits, 32 hex characters
- **SHA-1** - 160 bits, 40 hex characters
- **SHA-256** - 256 bits, 64 hex characters
- **SHA-512** - 512 bits, 128 hex characters

The hash I was handed was 64 hex characters, so it was SHA-256. No guessing about
the algorithm needed - just count.

### How cracking actually works

Since you can't invert the hash, you hash a pile of candidate guesses and look
for a match. A dictionary attack runs through common passwords; brute force
grinds through every combination up to some length.

This is also where **salting** earns its keep. A salt is a random value mixed
into the password before hashing, and it's why precomputed tables (rainbow
tables) don't help an attacker - every salt forces them to start over. But a
salt doesn't save a weak password. If someone's password is "password123", a
dictionary attack finds it salt or no salt.

The takeaway is the design principle behind it: for passwords you want a hash
that's **slow and salted** (something like bcrypt or Argon2), not a fast general
purpose hash like SHA-256. Fast is great for file integrity. For passwords, fast
just means the attacker can make more guesses per second.

## What I took away

The most useful idea from this whole project was that attacks combine. Pure
frequency analysis stalled, pure guessing on a salted hash is hopeless, but
frequency analysis plus context broke the cipher, and knowing the algorithm plus
a wordlist breaks weak passwords. Real attacks stack a few cheap advantages until
the hard problem stops being hard.
