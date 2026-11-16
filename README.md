# Vigenère Cipher

Enciphers and deciphers text using a polyalphabetic substitution controlled by a repeating keyword.

## Usage

```js
import { encipher, decipher } from './src/index.js';

encipher('ATTACKATDAWN', 'LEMON'); // 'LXFOPVEFRNHR'
decipher('LXFOPVEFRNHR', 'LEMON'); // 'ATTACKATDAWN'
```

## Why this exists

A small, dependency-free implementation of the classical Vigenère tableau. The trade-off is simplicity over configurability: the cipher only transforms the 26 ASCII letters A–Z (case-insensitively), and every other character passes through untouched. There are no options for custom alphabets or key auto-keying.

## Edge cases

- **Non-letters pass through and do not advance the key.** `encipher('A B', 'K')` yields `'B C'`, not `'B B'`. The space is copied verbatim and does not consume a key letter.
- **Case is preserved per letter.** `encipher('Attack', 'LEMON')` yields `'Lxfopv'`.
- **The key is normalised to uppercase A–Z only.** Digits, spaces, and punctuation in the key are silently dropped: `'K E Y'` and `'KEY'` are equivalent.
- **An empty key (after normalisation) throws.** `encipher('HELLO', '123')` raises an error, because there is no key material to use.

## Exports

- `encipher(text, key)` — returns the ciphertext.
- `decipher(text, key)` — returns the plaintext.
- `normalizeKey(key)` — returns the key with non-letters removed and the remainder uppercased.

## Design notes

The window stores values eagerly rather than keeping running aggregates. Running
sums drift with floating point over long streams, and recomputing from a small
buffer is cheap enough that the drift is not worth the speed.

## Performance

The window keeps a bounded buffer, so `push` is constant time and memory does not
grow with the length of the stream. `peak` and `trough` are linear in the window
size, which is the trade that keeps `push` cheap.

## Contributing

Issues and pull requests are welcome. Please keep the dependency list empty —
that constraint is the point of the project, not an oversight.

## Limitations

Values are coerced to floats, so very large integers lose precision. If you need
exact integer aggregates over a window, this is the wrong tool.

