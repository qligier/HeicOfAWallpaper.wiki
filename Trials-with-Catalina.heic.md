Trials with `Catalina.heic` on macOS Catalina (10.15.7). The light theme is activated, the timezone is Zürich/Switzerland, the location is 46.1908°N 6.1375°E.

Tips: when changing the time, the wallpaper is not always updated, or the image choice is inconsistent. To force an update, the wallpaper should be reapplied in "_Desktop & Screen Saver_" or `killall Dock`.

| Frame | Azimuth | Elevation |
|-------|---------|-----------|
| 0     | 270°    | 0°        |
| 1     | 70°     | -25°      |
| 2     | 80°     | -9°       |
| 3     | 90°     | 0         |
| 4     | 100°    | 10°       |
| 5     | 110°    | 25°       |
| 5     | 250°    | 25°       |
| 6     | 260°    | 10°       |
| 7     | 280°    | -9°       |
| 1     | 290°    | -25°      |

## 2023-02-27

| Time     | Transition |
|----------|---------|
| 00:00:00 | Image 1 |
| 04:59:39 | 1 → 2 |
| 05:50:13 | 2 → 3 |
| 06:30:59 | 3 → 4 |
| 07:21:59 | 4 → 5 |
| 17:00:47 | 5 → 6 |
| 17:51:47 | 6 → 0 |
| 18:32:33 | 0 → 7 |
| 19:23:05 | 7 → 1 |
| 23:59:59 | Image 1 |

Note the duration between times, 3034 sec, 2446 sec, 3060 sec, 34728 sec, 3060 sec, 2446 sec, 3032 sec. Very timely.

When setting the time to 04:00:00, an interesting message appears in the console:
![Screenshot 2023-02-27 at 04 00 16 (Custom)](https://user-images.githubusercontent.com/3299399/221632579-26a26c1f-7389-4b94-9560-073d983c0d3b.png)

If we add 3578.999207 seconds to 04:00:00.395562, we get 04:59:39.394769, the time at which it changes for the first time.
`DynamickDestop` (in `Dock`) is responsible for changing the wallpaper, that explains why `killall Dock` is effective.

With `otool -L /System/Library/PrivateFrameworks/DynamicDesktop.framework/DynamicDesktop`, we can see it uses the GeoServices:
```
qlig@mac ~ % otool -L /System/Library/PrivateFrameworks/DynamicDesktop.framework/DynamicDesktop 
/System/Library/PrivateFrameworks/DynamicDesktop.framework/DynamicDesktop:
	[...]
	/System/Library/PrivateFrameworks/GeoServices.framework/Versions/A/GeoServices (compatibility version 1.0.0, current version 1624.26.4)
	[...]
```

We calculate the azimuth and elevation values for Geneva, with [SunEarthTools](https://www.sunearthtools.com/dp/tools/pos_sun.php?lang=en) and [this script](https://gist.github.com/leptos-null/c88e8c3c0f9f6860c7500826031c8551#file-solar-m) for Apple values:
| Time     | Azimuth | Elevation | Azimuth Apple | Elevation Apple |
|----------|---------|-----------|---------------|-----------------|
| 04:59:39 | 75.79°  | -24.69°   | 75.9726°      | -23.8020°       |
| 05:50:13 | 85.35°  | -16.15°   | 85.6208°      | -15.1615°       |
| 06:30:59 | 92.78°  | -9.05°    | 92.9969°      | -8.1033°        |
| 07:21:59 | 101.9°  | -0.3°     | 102.1171°     | 0.4006°         |
| 17:00:47 | 244.49° | 11.83°    | 244.6863°     | 11.7453°        |
| 17:51:47 | 254.14° | 3.59°     | 254.3252°     | 3.6260°         |
| 18:32:33 |261.56° | -3.34°     | 261.6968°     | -2.7285°        |
| 19:23:05 | 270.53° | -11.95°   | 270.7627°     | -11.4375        |

The values are not equal, but close enough.

Apple says the sunrise is at 07:18:49 (101° ESE) and the sunset at 18:18:15 (259° W) for that day at that location. The meridian is at 12:48 (180° S).

That gives us:
|  Time/Frame  | Azimuth | Elevation |
|-----------|---------|-----------|
| Frame 1 | 70° | -25° |
| 04:59:39 | 75.9726° | -23.8020° |
| Frame 2 | 80° | -9° |
| 05:50:13 | 85.6208° | -15.1615° |
| Frame 3 | 90° | 0° |
| 06:30:59 | 92.9969° | -8.1033° |
| Frame 4 | 100° | 10° |
| 07:21:59 | 102.1171°     | 0.4006°         |
| Frame 5 | 110° (250°) | 25° |
| 17:00:47 | 244.6863°     | 11.7453°        |
| Frame 6 | 260° | 10° |
| 17:51:47 | 254.3252°     | 3.6260°         |
| Frame 0 | 270° | 0° |
| 18:32:33 | 261.6968°     | -2.7285°        |
| Frame 7 | 280° | -9° |
| 19:23:05 | 270.7627°     | -11.4375        |
| Frame 1 | 290° | -25° |


## 2023-01-01

00:00:00: Image 1<br>
04:44:34: 1 → 2: 86.9315° / -34.9699°<br>
05:39:09: 2 → 3: 96.6195° / -25.5409°<br>
06:22:59: 3 → 4: 103.9712° / -18.0834°<br>
07:18:01: 4 → 5: 113.1431° / -9.0642°<br>
17:28:15: 5 → 6: 241.9171° / -4.5002°<br>
18:24:59: 6 → 0: 251.5093° / -13.5050°<br>
18:46:06: 0 → 7: 255.0239° / -17.0078°<br>
19:19:32: 7 → 1: 260.5962° / -22.6522°<br>
23:59:59: Image 1<br>