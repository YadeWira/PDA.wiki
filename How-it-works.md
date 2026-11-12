# How it works

> **Not yet.** PDA is at the concept stage: there is no code and no release. This page fills in with the first release; until then the plan is in [doc/SCOPE.txt](https://github.com/YadeWira/PDA/blob/main/doc/SCOPE.txt).

The planned design, in four steps:

1. **Open the container**: ZIP, PDF, OLE2, MIME, CHM ... into a tree of
   streams. A stream can be another container (a ZIP inside an e-mail
   inside a PDF), so PDA recurses, with limits.
2. **Undo weak compression reversibly**: inflate and keep a small recipe
   (the zlib settings that rebuild the stream, or predictions plus
   differences when no settings do).
3. **Group and dispatch**: streams of the same kind are grouped (all XML
   together, all PDF content streams together) and each group goes to the
   codec that handles it: a sibling, tovyCT, or a PDA model.
4. **Rebuild and verify**: extraction redoes every step backwards, and
   compression checks that it does before anything is written.
