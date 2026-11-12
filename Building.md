# Building

FreePascal 3.2.2, no libraries (a C part comes later, with libpda):

    ./build.sh               # build/pda and build/tests/*
    sh .github/test.sh       # what CI runs on every platform

`.github/test.sh` runs the BLAKE3 vectors (`pas/tests/kat.txt`), the
container's tests (`test_format`), the command's checks
(`pas/tests/cli.sh`), `pda selftest`, and the round trip of every file in
`tests/doc`, then writes `hash.txt`: the SHA-256 of each sample's `.pda`,
which CI compares across the six platforms.

32-bit Linux: `scripts/fpc-i386.sh DIR` builds a 32-bit FreePascal, then
`FPC=DIR/fpc ./build.sh build32`.
