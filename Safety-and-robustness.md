# Safety and robustness

> **Not yet.** PDA is at the concept stage: there is no code and no release. This page fills in with the first release; until then the plan is in [doc/SCOPE.txt](https://github.com/YadeWira/PDA/blob/main/doc/SCOPE.txt).

PDA follows the family's rule: the original comes back byte for byte, or
nothing is written. Compressing decompresses the result and compares it
before writing; extracting checks the size and the stored BLAKE3 hash.
A stream PDA does not understand passes as bytes. Explicit limits on
nesting depth, expansion and stream count guard against archive bombs.
