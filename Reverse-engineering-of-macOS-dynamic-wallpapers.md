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


## Sources

* [High Efficiency Image File Format](https://en.wikipedia.org/wiki/High_Efficiency_Image_File_Format)
* [Reverse-engineering the dynamic wallpaper file format in macOS Mojave](https://gist.github.com/ole/6b6b5ef20fbec12e9227075e20c6e6ef)