# FAQ

**Is it lossless?** Yes, that is the whole point: the document comes back
byte for byte, or PDA writes nothing.

**Can I use it?** Not for anything useful yet: it builds and round-trips any
file, but it stores instead of compressing until the document parsers arrive.

**Why not one program for everything?** Each family member specialises in
one kind of data. PDA is the one that opens documents and hands each part
to the right member.

**What about encrypted documents?** They pass through as bytes: without
the key, the content is noise.

**Does it read old pack* files?** No; it is a new project with no
predecessor.
