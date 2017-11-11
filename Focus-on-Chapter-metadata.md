Centralized information about audio chapters and their various implementations.

## Recap

Standard | Marker | Supported fields | Specifications | Notes
---|---|---|---|---
ID3v1 | None | N/A |  |
APE tag | None | N/A |  | 
ID3v2 | CHAP / CTOC | Start timecode, End timecode, Start frame, End Frame, Title, Subtitle + any other ID3v2 field | [Link](http://id3.org/id3v2-chapters-1.0) | Very modular
Vorbis | CHAPTERnnnXXX | Start timecode, title, URL | [Link](https://wiki.xiph.org/Chapter_Extension) | Purely text-based, simple and efficient
MP4 | "Quicktime" chapters | Duration, title | [Link](https://developer.apple.com/standards/qtff-2001.pdf) - short paragraph about chapter lists | Text data muxed into the media stream (akin to subtitles) -> complex to read and write
MP4 | "Nero" chapters (CHPL) | Start timecode, title | None | Metadata-based -> simpler to use than QT chapters |

## ID3v2

ID3v2 chapters structure is organized around the __CTOC__ (table of contents) and __CHAP__ (chapter) fields

* CTOC basically lists all chapters, giving them an order. CTOC frames can be nested in one another, making it possible to even describe a tree structure
* CHAP describes a chapter : title, subtitle, starting and ending frame / timecodes... The format allows the use of any ID3v2 field to describe a chapter, which makes it _very_ flexible.

The standard is documented thoroughly at http://id3.org/id3v2-chapters-1.0

## Vorbis

Vorbis structure for chapters is very simple and efficient. It fits into "vanilla" Vorbis, as it is text-based.

The idea is to use basic frames to describe chapter metadata, prefixing them with "CHAPTERnnn" (e.g. CHAPTER001NAME=Prologue)

The standard is documented thoroughly at https://wiki.xiph.org/Chapter_Extension

## MP4

MP4 allows two methods for describing chapters : "Quicktime" chapters and "Nero" chapters

### Quicktime (QT) Chapters

The MP4 file format being the grandson of the Quicktime file format, they share many things in common, including chapter formatting.

Contrary to ID3v2 or Vorbis implementations, QT chapters are not described into a isolated metadata field somewhere in the header of the file. They are incorporated (multiplexed, to be more precise) into the media data stream itself. They "show up" at their own start timecodes, just like subtitles would. Actually, they __do__ use the same data structure as subtitles.

That being said, parsing QT chapters requires a bit more than peeking into the udta.meta atom : it requires to parse sample table information (track.mdia.minf.stbl) in order to locate "chapter samples" within the mdat atom.

_TBD when implementing_

Specifications for QT chapters are limited to a small paragraph in the Quicktime File Format, that explains how it works from a functional point of view : https://developer.apple.com/standards/qtff-2001.pdf

### Nero Chapters
"Nero" chapters are an alternative to Quicktime chapters implemented by Nero software suite. It aims at providing a simpler, metadata-based chapter description akin to Vorbis chapters.

They are implemented as a specific atom located at __moov.udta.chpl__

The contents of the atom is as follows

Type (1) | Data | Notes
---|---|---
int32 | Atom Size | As part of standard MP4 atom header
char[4] | Atom Name | As part of standard MP4 atom header; value is "chpl"
byte | Version | Atom version
int24 | Flags | Atom flags (none known so far)
byte | Reserved | Unknown reserved byte
int32 | Chapter count | Number of chapters
---|---|--- Following lines are repeated for each chapter
int64 | Chapter start time | Uses 100-nanosecond base; divide by 10 000 to get milliseconds
byte | String data size | Size of following string data
string | Chapter name | Uses UTF-8 encoding; size of binary data is declared on previous field

(1) : Big-Endian convention
 
To my knowledge, understanding of Nero chapters comes from retro-engineering, as there are no official specifications.


## Other formats

As far as I know, there is no other implementation of audio chapters. I wouldn't be surprised to see Vorbis-like chapters included informally in other standards, as theyr are portable to any tagging system without effort.