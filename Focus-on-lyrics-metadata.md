Centralized information about audio lyrics and their various implementations.

## Recap

Standard | Marker | Lyrics type | Specifications | Notes
---|---|---|---|---
ID3v1 | None | N/A |  |
APE tag | `LYRICS` | Unsynchronized | N/A | Plain text data
ID3v2 | `USLT` | Unsynchronized | N/A | Plain text data
ID3v2 | `SYLT` | Synchronized | [ID3v2.3](https://id3.org/id3v2.3.0#sec4.10) / [ID3v2.4](https://id3.org/id3v2.4.0-frames) | 
Vorbis | `LYRICS` | Unsynchronized | N/A | Plain text data
MP4 | `©lyr` | Unsynchronized | N/A | Plain text data
Matroska | `track.lyrics` | Unsynchronized | N/A | Plain text data
Windows Media | `WM/Lyrics` | Unsynchronized | N/A | Plain text data


## What's the deal with 'synchronized' and 'unsynchronized' lyrics?

"Synchronized" means the lyrics are associated with their timestamp, which is useful to display them in sync with the actual lyrics of the audio signal (e.g. karaoke).

Right now, only ID3v2 natively supports synchronized lyrics through its `SYLT` frame.


## Does that means we can't do karaoke out of files that aren't compatible with ID3v2?

Not at all - all metadata tagging standards have a plain text field to support unsynchronized lyrics. **That field can be used to store synchronized lyrics using a text-based standard.**

The most popular standards are 

Standard | Specifications | Notes
---|---|---
LRC | [Link](https://en.wikipedia.org/wiki/LRC_(file_format)) | 'LRC A2' extension allows to time groups of words inside a phrase
SRT | [Link](https://loc.gov/preservation/digital/formats//fdd/fdd000569.shtml) | 
ASS/SSA | [Link](http://www.tcax.org/docs/ass-specs.htm) | Not supported (yet) by ATL
TTML | [Link](https://www.w3.org/TR/ttml1/) | Not supported (yet) by ATL

When encountering such data, ATL automatically parses it into a `LyricsInfo.SynchronizedLyrics` structure.