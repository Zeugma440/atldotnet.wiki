# Library usage / Code snippets

[Reading an audio file (audio data & metadata)](#base)

[Updating metadata (textual fields)](#editTxt)

[Updating metadata (embedded pictures)](#editPic)

[Reading audio data only, without parsing any metadata](#audioOnly)

[Reading embedded pictures in a tag](#embeddedPics)

[Reading playlist contents](#playlist)

[Reading CUE Sheet contents](#cue)

[Listing supported file formats](#listSupport)

[Receiving ATL logs in your app](#logging)

Nota Bene : For much more use cases and working sample code, feel free to browse the ATL.test project (home of the many unit tests that ensure each commit still works as designed)


<a id="base"/>

## Reading an audio file (audio data & metadata)


	using ATL.AudioData;
	using System;

	// Load audio file information into memory
	Track theTrack = new Track("../../Resources/01 - Title Screen.mp3");

	// Display classic 'supported' field
	System.Console.WriteLine(theTrack.Duration);
	System.Console.WriteLine(theTrack.Bitrate);
	System.Console.WriteLine(theReader.IsVBR);
	System.Console.WriteLine(AudioReaderFactory.CF_LOSSY == theTrack.CodecFamily);
	System.Console.WriteLine(theTrack.Title);
	System.Console.WriteLine(theTrack.Artist);
	System.Console.WriteLine(theTrack.Album);
	System.Console.WriteLine(theTrack.Year);
	System.Console.WriteLine(theTrack.TrackNumber);
	System.Console.WriteLine(theTrack.DiscNumber);
	System.Console.WriteLine(theTrack.Genre);
	System.Console.WriteLine(theTrack.Comment);

	// Display any additional 'unsupported' fields (e.g. TXXX values in ID3v2, or any other custom tag)
	foreach (KeyValuePair<string,string> field in theTrack.AdditionalFields)
	{
		System.Console.WriteLine("Field " + field.Key + " : value = " + field.Value);
	}

<a id="editTxt"/>

## Updating metadata (textual fields)

	using ATL.AudioData;
	using System;

	// Load audio file information into memory
	Track theTrack = new Track("../../Resources/01 - Title Screen.mp3");

	// Modify metadata
	theTrack.Artist = "Hey ho";
	theTrack.Composer = "Oscar Wilde";

	// Save modifications on the disc
	theTrack.Save();


<a id="editPic"/>

## Updating metadata (embedded pictures)

	using ATL.AudioData;
	using System;

	// Load audio file information into memory
	Track theTrack = new Track("../../Resources/01 - Title Screen.mp3");

	// Delete first embedded picture (let's say it exists)
	theTrack.EmbeddedPictures.RemoveAt(1);

	// Add 'CD' embedded picture
	TagData.PictureInfo newPicture = new TagData.PictureInfo(Commons.ImageFormat.Gif, TagData.PIC_TYPE.CD);
	newPicture.PictureData = File.ReadAllBytes("../_Images/pic1.gif");
	theTrack.EmbeddedPictures.Add(newPicture);

	// Save modifications on the disc
	theTrack.Save();


<a id="audioOnly"/>

## Reading audio data only, without parsing any metadata


	using ATL.AudioData;
	using System;

	IAudioDataIO theReader = IAudioDataIO theReader = AudioDataIOFactory.GetInstance().GetDataReader("../../Resources/01 - Title Screen.mp3");

	AudioDataManager manager = new AudioDataManager(theReader);
	manager.ReadFromFile();

	System.Console.WriteLine(theReader.Duration);
	System.Console.WriteLine(theReader.BitRate);
	System.Console.WriteLine(theReader.IsVBR);
	System.Console.WriteLine(AudioReaderFactory.CF_LOSSLESS == theReader.CodecFamily);


<a id="embeddedPics"/>

## Reading embedded pictures in a tag


	using ATL.AudioReaders;
	using System;
	using System.Drawing;

	Track theTrack = new Track("../../Resources/01 - Title Screen_pic.mp3");

	Image picture = theTrack.GetEmbeddedPicture();

	

<a id="playlist"/>

## Reading playlist contents


	using ATL.PlaylistReaders;

	IPlaylistReader theReader = PlaylistReaders.PlaylistReaderFactory.GetInstance().GetPlaylistReader("../../Resources/playlist.m3u");

	foreach (string s in theReader.GetFiles())
	{
		System.Console.WriteLine(s);
	}


<a id="cue"/>

## Reading CUE Sheet contents


	using ATL.CatalogDataReaders;

	ICatalogDataReader theReader = CatalogDataReaderFactory.GetInstance().GetCatalogDataReader("../../Resources/duck hunt.cue");

	System.Console.WriteLine(theReader.Artist);
	System.Console.WriteLine(theReader.Title);
	foreach(Track t in theReader.Tracks)
	{
	   System.Console.WriteLine(">" + t.Title);
	}


<a id="listSupport"/>

## Listing supported file formats


	using System;
	using System.Text;
	using ATL.AudioReaders;

	StringBuilder filter = new StringBuilder("");

	foreach (Format f in ATL.PlaylistReaders.PlaylistReaderFactory.GetInstance().getFormats())
	{
		if (f.Readable)
		{
			foreach (String extension in f)
			{
				filter.Append(extension).Append(";");
			}
		}
	}
	// Removes the last separator
	filter.Remove(filter.Length - 1, 1);


<a id="logging"/>

## Receiving ATL logs in your app


	using ATL.Logging;
	using System.Collections.Generic;


	public class LoggingTest : ILogDevice
	{
		Log theLog = new Log();
		IList<Log.LogItem> messages = new List<Log.LogItem>();

		public LoggingTest()
		{
			LogDelegator.SetLog(ref theLog);
			theLog.Register(this);
		}

		public void TestSyncMessage()
		{
			messages.Clear();

			LogDelegator.GetLocateDelegate()("file name");
			LogDelegator.GetLogDelegate()(Log.LV_DEBUG, "test message");

			System.Console.WriteLine(messages[0](0).Message);
		}

		public void DoLog(Log.LogItem anItem)
		{
			messages.Add(anItem);
		}
	}
