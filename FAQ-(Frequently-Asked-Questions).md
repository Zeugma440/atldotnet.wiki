**Integration**

[OK, I've downloaded the library. Now what ? Where do I start ?](#FAQI.1)

[I'm not interested in contributing to ATL and I need the XXX feature for my app. When will the XXX feature be implemented ?](#FAQI.2)

[Is there any way to see ATL in action on a specific music collection before integrating the library ?](#FAQI.3)


**Development**

[What are Dummy classes used for ?](#FAQD.1)

[Really, some sections of the code could be better if XXX](#FAQD.3)


**Misc.**

[Help ! I don't know anything about programming, I just want to read XXX data from my audio files and write it into a list](#FAQM.1)

[What's on the IO branch ?](#FAQM.2)


## Integration

<a id="FAQI.1"/>

**OK, I've downloaded the library. Now what ? Where do I start ?**

You might want to read the [Usage / Code snippets](Usage-_-Code-snippets) section of the documentation to get started with using ATL in your project.

<a id="FAQI.2"/>

**I'm not interested in contributing to ATL and I need the XXX feature for my app. When will the XXX feature be implemented ?**

You are welcome to use [the Issues area](https://github.com/Zeugma440/atldotnet/issues) to suggest and discuss new features.

<a id="FAQI.3"/>

**Is there any way to see ATL in action on a specific music collection before integrating the library ?**

I'm maintaining a fully native C# application called [Ethos Cataloger](https://trello.com/b/ZAzRjbXZ/ethos-cataloger), which is based on the latest version of ATL .NET. You're welcome to download it, scan your own audio files and even export the results on multiple output formats.


## Development

<a id="FAQD.1"/>

**What are Dummy classes used for ?**

DummyReader and DummyTag are used whenever ATL does not know how to read data (e.g. no parsable metadata in DTS files / trying to read an unsupported audio format with ATL)


<a id="FAQD.3"/>

**Really, some sections of the code could be better if XXX**

ATL .NET is a project I'm maintaining during my free time, with the knowledge I've acquired by personal research on C#/.NET features and digital audio. I know it's not perfect, but it reaches its primary goal, i.e. scanning thousands of tracks from my music library in a matter of seconds.

Anyway, you're welcome to fork and submit any improvement, or discuss design and implementation choices on [the Issues area](https://github.com/Zeugma440/atldotnet/issues).


## Misc.

<a id="FAQM.1"/>

**Help ! I don't know anything about programming, I just want to read XXX data from my audio files and write it into a list**

You might be interested in using [Ethos Cataloger](https://trello.com/b/ZAzRjbXZ/ethos-cataloger), which is based on the latest version of ATL .NET. You're welcome to download it, scan your own audio files and export the results on multiple output formats.


<a id="FAQM.2"/>

**What's on the IO branch ?**

The IO branch is the testing grounds for a major overhaul of the library which includes :

  * Tag editing !
  * Access to all metadata, not only fields that are mapped to hardcoded getters / setters
  * More abstractions, less "dumb" code to be written to add a new format and/or a new metadata field
  * Performance improvements
  
It is currently being tested extensively, and will be merged with the main branch once all currently supported audio formats are covered.


*What's the progress so far ?*

Tagging standards covered : ID3v1, ID3v2, APE tag

Audio formats covered : MP3, MP4/AAC/M4A, WMA/ASF, OGG Vorbis, OPUS, FLAC, MPC/MP+, AC3, DSF/DSD, DTS, APE, MIDI, MOD, IT


*Will it require changes to change the way my program invoke ATL ?*

AUDIO FILES
  
Reading an audio file by using the Track class (see Usage / Code Snippets) won't change.
  
However, most classes under AudioReaders package will disappear in favor of the new AudioData package.


PLAYLISTS & CUESHEETS

Playlists and cuesheets classes won't change in the near future