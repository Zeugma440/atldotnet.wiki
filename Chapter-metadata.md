# Chapter metadata

Centralized information about chapters and their various implementations.

## ID3v2

ID3v2 chapters structure is organized around the __CTOC__ (table of contents) and __CHAP__ (chapter) fields

* CTOC basically lists all chapters, giving them an order. CTOC frames can be nested in one another, making it possible to even describe a tree structure
* CHAP describes a chapter : title, subtitle, starting and ending frame / timecodes... The format allows the use of any ID3v2 field to describe a chapter, which makes it _very_ flexible.

The structure is documented thoroughly at http://id3.org/id3v2-chapters-1.0

## Vorbis

