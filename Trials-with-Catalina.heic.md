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

0:00:00: Image 1<br>
4:59:39: 1 → 2<br>
5:50:13: 2 → 3<br>
6:30:59: 3 → 4<br>
7:21:59: 4 → 5<br>
17:00:47: 5 → 6<br>
17:51:47: 6 → 0<br>
17:32:33: 0 → 7<br>
19:23:05: 7 → 1<br>
23:59:59: Image 1<br>

When setting the time to 4:00:00, an interesting message appears in the console:

If we add 3578.999207 seconds to 4:00:00.395562, we get 4:59:39.394769, the time at which it changes for the first time.
`DynamickDestop` (in `Dock`) is responsible for changing the wallpaper, that explains why `killall Dock` is effective.

With `otool -L /System/Library/PrivateFrameworks/DynamicDesktop.framework/DynamicDesktop`, we can see it uses the GeoService:


We calculate the azimuth and elevation values for Zürich (the timezone set):
| Time     | Azimuth | Elevation |
|----------|---------|-----------|
| 4:59:39  | 77.01°  | -22.98°   |
| 5:50:13  | 86.81°  | -14.43°   |
| 6:30:59  | 94.34°  | -7.48°    |
| 7:21:59  | 103.66° | 1.04°     |
| 17:00:47 | 246.17° | 9.84°     |
| 17:51:47 | 255.86° | 1.69°     |
| 18:32:33 | 263.2°  | -4.95°    |
| 19:23:05 | 272.56° | -13.56°   |


twilight | Sunrise | Sunset | Azimuth Sunrise | Azimuth Sunset
-- | -- | -- | -- | --
twilight -0.833° | 07:10:38 | 18:07:19 | 101.57° | 258.69°
Civil twilight -6° | 06:39:45 | 18:38:11 | 95.93° | 264.33°
Nautical twilight -12° | 06:04:18 | 19:13:43 | 89.46° | 270.84°
Astronomical twilight -18° | 05:28:48 | 19:49:18 | 82.82° | 277.52°
