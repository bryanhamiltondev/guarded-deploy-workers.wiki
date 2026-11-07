# Anatomy of a needle

A **needle** is the exact string your patch replaces. It is the single most fragile
part of the pattern: everything else in `GuardedWorker` is mechanical, but the needle
is judgment, and bad judgment here means a partial patch, a double patch, or a
silently-missed region.

## Rule 1: Copy from live bytes, never from memory

The needle must come from the file as it exists **on the server right now**, not from
your local copy, not from the template you shipped three versions ago, and never from
what you *think* you wrote. Em dashes arrive as HTML entities, `->` arrives as
`&rarr;`, attributes arrive single-quoted when you wrote them double-quoted. If you
have not seen the live bytes, ship a read-only probe first:

```php
$src = file_get_contents($path);
foreach (preg_split('/\n/', $src) as $n => $line) {
    if (strpos($line, 'legacy-banner') !== false) {
        echo ($n + 1) . ': ' . htmlspecialchars($line) . "\n";
    }
}
```

One probe round-trip is cheaper than one corrupted production file.

## Rule 2: Uniqueness is the whole contract

The `guard()` call requires the needle to appear **exactly once**. That number matters
in both directions:

- **count = 0**: the file changed since you probed. Your model is stale. Abort.
- **count = 2+**: `str_replace` patches every match. If you only meant to patch one,
  you just corrupted the other one. Abort.

Neither case is recoverable by trying harder - both mean stop and re-probe. That is
why `GuardedWorker::guard()` dies before any write happens.

## Rule 3: Shortest string that carries all the meaning

Too long, and one byte of drift (a new attribute, reordered classes) breaks the match.
Too short, and you match in places you never meant. Aim for the **tightest string that
still encodes the intent**:

```
<div class="legacy-banner">                  <- good: class + tag + bracket
<div class="legacy">                         <- too short: matches legacy-banner-2
<div class="legacy-banner" data-old="1">     <- too long: breaks when data-old is dropped
```

## Rule 4: A replacement can break the next deploy's needles

When your replacement string contains a variant of the needle, future workers probing
for the original needle will now find **two** matches: the untouched real one and your
patched one. This is how patches poison later patches. Prefer replacements that
**remove or mark** rather than duplicate: add a `data-<marker>` attribute and hide, or
replace the block outright - do not append a second copy of a similar structure.

## Rule 5: Needles in code need the same rigor

PHP/JS bodies are needles too, and the same rules apply with one addition: map the
control flow around the inject point before you touch it. Code that **creates** a
value must run before the branch that **tests** it - an inject placed after its own
test renders nothing, on every page, silently. That failure mode has its own page:
[Failure modes](https://github.com/bryanhamiltondev/guarded-deploy-workers/wiki/Failure-modes).
