macOS Mojave (10.14) introduced dynamic wallpapers.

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
		<integer>15</integer>
	</dict>
	<key>si</key>
	<array>
		<dict>
			<key>a</key>
			<real>-0.3427528387535028</real>
			<key>z</key>
			<real>270.9334057827345</real>
			<key>i</key>
			<integer>0</integer>
		</dict>
		<dict>
			<key>a</key>
			<real>-10.239758644725045</real>
			<key>z</key>
			<real>81.77588714480999</real>
			<key>i</key>
			<integer>1</integer>
		</dict>
		<dict>
			<key>a</key>
			<real>-4.247734408075456</real>
			<key>z</key>
			<real>86.33545030477751</real>
			<key>i</key>
			<integer>2</integer>
		</dict>
		<dict>
			<key>a</key>
			<real>1.3890866331008431</real>
			<key>z</key>
			<real>90.81267037496195</real>
			<key>i</key>
			<integer>3</integer>
		</dict>
		<dict>
			<key>a</key>
			<real>7.167168970526129</real>
			<key>z</key>
			<real>95.30740958876589</real>
			<key>i</key>
			<integer>4</integer>
		</dict>
		<dict>
			<key>a</key>
			<real>13.08619419164163</real>
			<key>z</key>
			<real>99.92062963268938</real>
			<key>i</key>
			<integer>5</integer>
		</dict>
		<dict>
			<key>a</key>
			<real>40.41563946490428</real>
			<key>z</key>
			<real>129.18652208191958</real>
			<key>i</key>
			<integer>6</integer>
		</dict>
		<dict>
			<key>a</key>
			<real>53.43347266172774</real>
			<key>z</key>
			<real>182.2330942549791</real>
			<key>i</key>
			<integer>7</integer>
		</dict>
		<dict>
			<key>a</key>
			<real>38.793128200638634</real>
			<key>z</key>
			<real>233.5515919580959</real>
			<key>i</key>
			<integer>8</integer>
		</dict>
		<dict>
			<key>a</key>
			<real>11.089423171265878</real>
			<key>z</key>
			<real>261.87159046576664</real>
			<key>i</key>
			<integer>9</integer>
		</dict>
		<dict>
			<key>a</key>
			<real>5.1845753236736245</real>
			<key>z</key>
			<real>266.4432737071051</real>
			<key>i</key>
			<integer>10</integer>
		</dict>
		<dict>
			<key>a</key>
			<real>-6.248309374122789</real>
			<key>z</key>
			<real>275.44204536695247</real>
			<key>i</key>
			<integer>11</integer>
		</dict>
		<dict>
			<key>a</key>
			<real>-12.20770735214888</real>
			<key>z</key>
			<real>280.07031589401174</real>
			<key>i</key>
			<integer>12</integer>
		</dict>
		<dict>
			<key>a</key>
			<real>-39.48933951993012</real>
			<key>z</key>
			<real>309.41857318745144</real>
			<key>i</key>
			<integer>13</integer>
		</dict>
		<dict>
			<key>a</key>
			<real>-52.75318137879935</real>
			<key>z</key>
			<real>2.1750965538675473</real>
			<key>i</key>
			<integer>14</integer>
		</dict>
		<dict>
			<key>a</key>
			<real>-38.04743388682423</real>
			<key>z</key>
			<real>53.50908581251309</real>
			<key>i</key>
			<integer>15</integer>
		</dict>
	</array>
</dict>
</plist>
```

The _si_ array contains 16 dictionaries, one for each frame.
In those:
* _i_ is the frame index;
* _a_
* _z_

## Sources

* [High Efficiency Image File Format](https://en.wikipedia.org/wiki/High_Efficiency_Image_File_Format)
* [Reverse-engineering the dynamic wallpaper file format in macOS Mojave](https://gist.github.com/ole/6b6b5ef20fbec12e9227075e20c6e6ef)