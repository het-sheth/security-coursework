# Buffer Overflows

This project was the one that made memory safety click for me. You're given C
programs that read input into fixed-size buffers without checking how big the
input is, and your job is to feed them carefully sized input that does something
the program was never supposed to do - leak a secret, call a hidden function, or
redirect where the program returns.

## The root cause, in one sentence

Every single task came back to the same mistake: **copying data into a buffer
without checking how much space the buffer has.** The usual culprits are
`strcpy`, `sprintf` with `%s`, and `sscanf` with `%s`. None of them ask "does
this actually fit?"

```c
void vulnerable(char *input) {
    char buf[64];
    strcpy(buf, input);   // copies until it hits a null byte - length be damned
}
```

If `input` is longer than 64 bytes, `strcpy` keeps writing right past the end of
`buf` into whatever sits next to it in memory. That "whatever" is the whole game.

## Why the stack makes this dangerous

Local variables, saved registers, and the **return address** (where the function
jumps back to when it finishes) all live together on the stack. Picture the stack
as a stack of trays. Your buffer is your tray. If you overfill it, you don't just
make a mess on your own tray - you spill down onto the trays underneath, and one
of those trays is the note that says "go back here when you're done."

So by overflowing one buffer, you can reach and rewrite things you were never
given access to.

## The progression of attacks

The tasks escalated in a way that mapped nicely onto how real exploits get more
powerful:

1. **Clobber an adjacent secret.** Overflow the buffer just far enough that the
   copy's trailing null byte lands on top of a neighboring secret value and
   wipes it. No code execution yet - just proving you can corrupt data next door.
2. **Overwrite a function pointer.** If the program stores a pointer to a
   function and calls it later, overflowing into that pointer lets you swap in
   the address of a different function. Now you're controlling *which code runs*.
3. **Overwrite the return address.** The big one. Land your overflow on the saved
   return address, and when the function returns, it jumps wherever you pointed
   it - for example, into a function that was never meant to be reachable.

I'm keeping the exact offsets and payloads out of this writeup on purpose, but
the shape of the payload is always the same: enough padding to fill the buffer
and reach the target, followed by the address you want to land there.

```
[ padding bytes to fill the buffer ........ ][ target address ]
```

## What I found

The unsettling part was how little it takes. There's no magic - one missing
bounds check is the entire vulnerability. The same input field that's supposed to
hold a name becomes a way to choose what the program does next. Input and control
flow are supposed to be separate worlds, and a buffer overflow quietly merges
them.

## What I took away

This project is basically the origin story for a pile of defenses that modern
systems turn on by default:

- **Stack canaries** - a known value placed before the return address; if it gets
  trampled, the program aborts instead of returning into attacker-controlled code.
- **ASLR** - randomizing memory addresses so you can't just hardcode where to jump.
- **NX / DEP** - marking the stack non-executable so injected code won't run.
- **Safer functions** - `strncpy`, `snprintf`, and friends that take a length.

Each one raises the cost of the exact attacks I'd just pulled off. Seeing the
attack first and the defense second is what made the defenses feel obvious
instead of like arbitrary checkboxes.
