__v2.2 (yet to be announced)__

_Functional_
* Smarter detection of ID3v2 comments. Comments with description (e.g. "Catalog number") now appear as additional fields, and are persisted as TXXX fields, except for iTunes-specific tags (iTunNORM, iTunSMPB, iTunPGAP) that need to appear inside a "Comment" field

***

__v2.1 (2017.10.23)__

_Tech stuff_
* No external dependency to OpenCover
* Compatibility with .NET Core 2.0 & .NET Standard 2.0 (System.Drawing is replaced by Commons.ImageUtils)

_Functional_
* Track class now allows to retrieve all embedded pictures (not just the first one)
* Public methods to easily add, update and remove metadata using the Track class
* Public methods to easily add, update and remove embedded pictures using the Track class

_Bugfixes_
* ID3v2 : Read cleaner values from UTF-16 encoded TXXX fields

***

__v2.0 (2017.09.24)__

Start of current changelog