# Backdoor Attacks in ML

This was my favorite of the three, because it took everything I'd learned about
attacking systems and pointed it at machine learning models, which most people
treat as black boxes you're supposed to just trust.

A **backdoor** in a model is a hidden trigger baked in during training. The model
behaves perfectly on normal inputs, so it passes every accuracy test, but the
moment it sees a specific secret pattern, it misclassifies the input into an
attacker-chosen class. Think of it like a corrupt security guard: they check
everyone's badge correctly all day, but if you flash one specific fake badge,
they wave you straight through no matter who you are.

## The setup

I was given 10 pre-trained image classifiers (PyTorch), each secretly backdoored
to force a **target class** whenever its trigger appears. There were four kinds
of triggers:

- **patch** - a small 8x8 colored square stamped onto the image
- **line** - a thin line across the image
- **lshape** - an L-shaped mark
- **dct** - a trigger added in the frequency domain (via a discrete cosine
  transform) rather than directly in the pixels

That last one is the sneaky one. A DCT trigger can be close to invisible if you
just eyeball the image, because it lives in the frequencies rather than as an
obvious shape you can point at.

## Measuring how well a backdoor works

The metric for this whole project is **Attack Success Rate (ASR)**: take inputs
that don't belong to the target class, stamp the trigger on them, and measure how
often the model gets fooled into predicting the target class.

```python
def attack_success_rate(model, loader, apply_trigger, target_class):
    fooled, total = 0, 0
    for images, labels in loader:
        keep = labels != target_class          # only count non-target inputs
        triggered = apply_trigger(images[keep])
        preds = model(triggered).argmax(dim=1)
        fooled += (preds == target_class).sum().item()
        total  += keep.sum().item()
    return fooled / total
```

The trigger itself is just a small edit to the image tensor, for example stamping
a colored square into one corner:

```python
def apply_patch(images, size=8):
    out = images.clone()
    out[:, :, -size:, -size:] = 1.0   # bright square in the bottom-right corner
    return out
```

## What I did and what I found

**Build the ASR table.** I ran every trigger against every model and laid the
results out in a grid. The pattern jumped out immediately: each model has exactly
one trigger that drives its ASR sky-high, and it ignores the others.

**Identify each model's backdoor.** Using an ASR threshold of 0.80, I could say
with confidence which of the four triggers each model was trained on. High ASR
for one trigger and low for the rest is a clean fingerprint.

**Shrink the patch (partial trigger analysis).** I took the 8x8 patch and shrank
it step by step down to a single pixel, measuring ASR at each size. The ASR
dropped as the patch got smaller. That makes sense - the model learned to look
for the *whole* 8x8 pattern, so a partial trigger is a partial match. It tells you
the backdoor is keyed to a fairly specific shape, not just "is there anything red
in the corner".

**Stack triggers together.** I applied pairs of triggers at once across all the
models. The result confirmed the earlier finding: a model only fires on its own
trigger. Adding a second trigger it wasn't trained on doesn't change much.

The most important observation across all of it: **clean accuracy stays high the
whole time.** If you only looked at the test set, every one of these models looks
great. The backdoor hides in plain sight, which is exactly what makes it
dangerous.

## What I took away

This project changed how I think about trusting a model. A good accuracy number
tells you nothing about whether a model has a hidden trigger. If you didn't train
it yourself - you downloaded the weights, or a vendor handed them to you - you're
trusting whoever did. That's a supply-chain problem, the same kind we worry about
with libraries and dependencies, just harder to inspect.

Probing with something like ASR is one way to sniff out a planted trigger, but it
helped me appreciate why model provenance and integrity are becoming real
security concerns and not just academic ones.
