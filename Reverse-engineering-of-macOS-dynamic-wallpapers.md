

## Different dynamics

1. Choosing the wallpaper depending on the light or dark theme that is enabled;
2. choosing the wallpaper depending on the time of the day;
3. choosing the wallpaper depending on the sun position.

## File format

The file used here for example is the updated _Catalina.heic_.
Passing the file in [exiftool](https://exiftool.org) (`exiftool -k -G Catalina.heic`) gives us:
```
[ExifTool]      ExifTool Version Number         : 12.47
[File]          File Name                       : Catalina.heic
[File]          File Type                       : HEIC
[File]          File Type Extension             : heic
[File]          MIME Type                       : image/heic
[File]          Image Width                     : 6016
[File]          Image Height                    : 6016
[QuickTime]     Major Brand                     : High Efficiency Image Format HEVC still image (.HEIC)
[QuickTime]     Handler Type                    : Picture
[QuickTime]     Image Spatial Extent            : 6016x6016
[QuickTime]     Image Spatial Extent            : 6016x6016
[QuickTime]     Image Spatial Extent            : 6016x6016
[QuickTime]     Image Spatial Extent            : 6016x6016
[QuickTime]     Image Spatial Extent            : 6016x6016
[QuickTime]     Image Spatial Extent            : 6016x6016
[QuickTime]     Image Spatial Extent            : 6016x6016
[QuickTime]     Image Spatial Extent            : 6016x6016
[XMP]           XMP Toolkit                     : XMP Core 5.4.0
[XMP]           Solar                           : YnBsaXN0MDDSAQIDCFJhcFJzadIEBQYHUWxRZBAAEAGqCQ8SFhkdISMmKdMKCwwNDgZRYVF6UWkjAAAAAAAAAAAjQHDgAAAAAADTCgsMEBEHI8A5AAAAAAAAI0BRgAAAAAAA0woLDBMUFSPAIgAAAAAAACNAVAAAAAAAABAC0woLDA0XGCNAVoAAAAAAABAD0woLDBobHCNAJAAAAAAAACNAWQAAAAAAABAE0woLDB4fICNAOQAAAAAAACNAW4AAAAAAABAF0woLDB4iICNAb0AAAAAAANMKCwwaJCUjQHBAAAAAAAAQBtMKCwwTJygjQHGAAAAAAAAQB9MKCwwQKgcjQHIgAAAAAAAACAANABAAEwAYABoAHAAeACAAKwAyADQANgA4AEEASgBRAFoAYwBqAHMAfAB+AIUAjgCQAJcAoACpAKsAsgC7AMQAxgDNANYA3QDmAOgA7wD4APoBAQAAAAAAAAIBAAAAAAAAACsAAAAAAAAAAAAAAAAAAAEK
[Composite]     Image Size                      : 6016x6016
[Composite]     Megapixels                      : 36.2
```

Dynamic wallpapers are only [heif](https://en.wikipedia.org/wiki/High_Efficiency_Image_File_Format) files (with the `.heic` extension).
This one is interestingly a square image (6016x6016).
The _Image Spatial Extent_ metadata (and others) indicate there are 8 different images in this single file.

## XMP

The _Solar_ metadata is interesting, its value seems encoded in base64.
Decoding it gives a string that looks like `bplist00`, _bplist_ being the magic number of a [binary property list](https://en.wikipedia.org/wiki/Property_list#Format).

Converting the binary property list to xml gives the following:
```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
	<key>ap</key>
	<dict>
		<key>l</key>
		<integer>0</integer>
		<key>d</key>
		<integer>1</integer>
	</dict>
	<key>si</key>
	<array>
		<dict>
			<key>a</key>
			<real>0.0</real>
			<key>z</key>
			<real>270.0</real>
			<key>i</key>
			<integer>0</integer>
		</dict>
		<dict>
			<key>a</key>
			<real>-25.0</real>
			<key>z</key>
			<real>70.0</real>
			<key>i</key>
			<integer>1</integer>
		</dict>
		<dict>
			<key>a</key>
			<real>-9.0</real>
			<key>z</key>
			<real>80.0</real>
			<key>i</key>
			<integer>2</integer>
		</dict>
		<dict>
			<key>a</key>
			<real>0.0</real>
			<key>z</key>
			<real>90.0</real>
			<key>i</key>
			<integer>3</integer>
		</dict>
		<dict>
			<key>a</key>
			<real>10.0</real>
			<key>z</key>
			<real>100.0</real>
			<key>i</key>
			<integer>4</integer>
		</dict>
		<dict>
			<key>a</key>
			<real>25.0</real>
			<key>z</key>
			<real>110.0</real>
			<key>i</key>
			<integer>5</integer>
		</dict>
		<dict>
			<key>a</key>
			<real>25.0</real>
			<key>z</key>
			<real>250.0</real>
			<key>i</key>
			<integer>5</integer>
		</dict>
		<dict>
			<key>a</key>
			<real>10.0</real>
			<key>z</key>
			<real>260.0</real>
			<key>i</key>
			<integer>6</integer>
		</dict>
		<dict>
			<key>a</key>
			<real>-9.0</real>
			<key>z</key>
			<real>280.0</real>
			<key>i</key>
			<integer>7</integer>
		</dict>
		<dict>
			<key>a</key>
			<real>-25.0</real>
			<key>z</key>
			<real>290.0</real>
			<key>i</key>
			<integer>1</integer>
		</dict>
	</array>
</dict>
</plist>
```

The _si_ array contains 10 dictionaries, more than there are images in the file.
In those:
* _i_ is the image index (images 1 and 5 are used twice each);
* _a_ is the sun elevation;
* _z_ is the sun azimuth.

## Sources

* [High Efficiency Image File Format](https://en.wikipedia.org/wiki/High_Efficiency_Image_File_Format)
* [Reverse-engineering the dynamic wallpaper file format in macOS Mojave](https://gist.github.com/ole/6b6b5ef20fbec12e9227075e20c6e6ef)