# Using pda

Today `pda` takes any file and stores it in a `.pda`: the parsers and
codecs come later, so it does not compress yet. The commands and their
guarantees are already the family's.

    pda a [options] FILE...     report.pdf -> report.pdf.pda
    pda x [options] FILE...     report.pdf.pda -> report.pdf
    pda list FILE...            original size, stored size, hash
    pda t FILE...               extract and verify in memory, write nothing
    pda info FILE...            the structure, and what pda does with it
    pda report [FILE]           a bug report (no document contents)
    pda bench FILE...           a, a --no-verify and x, timed
    pda selftest                the samples inside the binary
    pda --version               the build and the system

Exit codes: 0 ok, 1 a file failed, 2 usage error, 3 a bug in PDA;
130/143/129/141 after SIGINT/SIGTERM/SIGHUP/SIGPIPE. An existing output is
replaced only with `-f`, and only by something that verified.

Every switch is in [doc/CLI.md](https://github.com/YadeWira/PDA/blob/main/doc/CLI.md).
