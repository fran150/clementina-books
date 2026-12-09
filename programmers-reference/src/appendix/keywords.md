# A. BASIC keywords and tokens

Every keyword with its syntax and a one-line summary, in the order of the token
numbers. The full entries are in [the dictionary](../dictionary/index.md).

{{#include ../../../tables/basic-keywords.md}}

## Tokens

When BASIC stores a line, it replaces each keyword with a **token**;
everything else stays as typed. A token is one byte, `$80-$CB` or `$FE`, or
two: a prefix, `$FC`, `$FD` or `$FF`, then a second byte. Microsoft's
keywords and a few of Clementina's take one byte, most of Clementina's two
([Mapping Clementina](../../../mapping/src/cpu/basic-workspace.md) shows the
layout of a stored line). A program that reads or writes BASIC's program text
needs these numbers.

{{#include ../../../tables/basic-tokens.md}}
