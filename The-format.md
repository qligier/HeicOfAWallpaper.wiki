## XMP

### Solar

The dynamic wallpaper information is stored in the "apple_desktop:solar" (`xmlns:apple_desktop="http://ns.apple.com/namespace/1.0/"`) XMP metadata.

* **ap**: _dict_. The light/dark theme automation.
  * **d**: _int_. The image index for the dark theme.
  * **l**: _int_. The image index for the light theme.
* **si**: _array of dict_. The solar-based dynamic
  * **i**: _int_. The index of the image to use. You can use multiple times the same image and store it once.
  * **a**: _float_. The elevation of the sun at the time and place the image is (supposedly) taken.
  * **z**: _float_. The azimuth of the sun at the time and place the image is (supposedly) taken.

### Time

The dynamic wallpaper information is stored in the "apple_desktop:h24" XMP metadata.
* **ap**: _dict_. The light/dark theme automation.
  * **d**: _int_. The image index for the dark theme.
  * **l**: _int_. The image index for the light theme.
* **ti**: _array of dict_. The time-based dynamic
  * **i**: _int_. The index of the image to use. You can use multiple times the same image and store it once.
  * **t**: _float_. The time when to change. It is between 0 and 1, 0 being 0:00, 0.25 is 6:00, 0.5 is 12:00, etc.

### Appearance

The dynamic wallpaper information is stored in the "apple_desktop:apr" XMP metadata.
It allows automatically choosing an image depending on the light or dark theme used.
* **d**: _int_. The image index for the dark theme.
* **l**: _int_. The image index for the light theme.


## When to change the image

### Solar

It requires knowing the solar position at the current position of the user.

### Time

This one is easy. The **i** value (in **ti** entries) is a decimal number between 0 and 1, and is a simple mapping of the daytime:
* 0.00 is 0:00
* 0.25 is 6:00
* 0.5 is 12:00
* 0.75 is 18:00
* 1 is 0:00 again
* 0.333 is 4:00
* 0.02083 is 0:30

### Appearance

Simply take the image corresponding to the current theme (light or dark).

## Useful resources

They did much of the work:

* [macOS Dynamic Desktop](https://nshipster.com/macos-dynamic-desktop/)
* [Mojave-dynamic-wallpapers](https://gist.github.com/leptos-null/c88e8c3c0f9f6860c7500826031c8551)
* [Dynamic Wallpapers in macOS Catalina](https://harshil.net/blog/dynamic-wallpapers-in-macos-catalina)
* [Reverse-engineering the dynamic wallpaper file format in macOS Mojave](https://gist.github.com/ole/6b6b5ef20fbec12e9227075e20c6e6ef)
* [Console application for creating dynamic wallpapers for macOS Mojave and newer](https://github.com/mczachurski/wallpapper)