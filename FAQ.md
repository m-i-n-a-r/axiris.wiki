# FAQ

### The blur doesn't work, why?
Since Android 13, apps can't read your wallpaper anymore, launchers included. So Axiris can only blur a wallpaper it knows about: set it from **Manage > Change wallpaper** and the blur (and the colors taken from it) will work. If you change the wallpaper from somewhere else, Axiris notices it and turns the blur off, telling you why.

Live wallpapers can't be blurred for the same reason. **Muzei** is the one exception: turn on the Muzei option in the settings and Axiris will use the current artwork.

### I don't see the notification dots
Notification dots need the **notification access**, a special permission you give from the system settings. Axiris asks for it when you turn the dots on. Nothing leaves your phone: the notifications are only used to show the dots and the notification panel of each app.

### Why can't I see the shortcuts of my apps?
Android gives the shortcuts of the other apps only to the **default launcher**. Set Axiris as default and they'll show up, both in the long press menu and in the search.

### Where does the weather come from?
From [Open-Meteo](https://open-meteo.com/), with no account and no key. Your position is a rough one, based on your internet connection, so no location permission is needed. If you prefer, you can pin a city in the weather settings, or allow the approximate location from there.

### Which permissions does Axiris use?
Only the ones needed by the features you turn on. Contacts, calendar and location are asked when you enable the feature that uses them (contacts in the search, events in the clock and in the search, your city for the weather), never at startup. The others are the usual ones for a launcher, granted by the system without asking: vibration, internet, setting the wallpaper, the list of installed apps and so on.

### How do I back up my settings?
From the settings you can export everything to a file and import it back later, on the same phone or on a new one. Themes can be shared too, as `.axtheme` files: open one from any file manager and Axiris will offer to apply it.

### What's kids mode?
A mode that makes Axiris almost unusable for a kid: no wallpaper, no icons, names without vowels, gestures off and more. To turn it off you need to authenticate, so a curious kid can't just switch it off.

### Are there secret dials?
Yes, a few. No, I won't tell you how to find them 😄 Once you find one, it stays in your dial styles.

### I found a bug / I have an idea
Great, open an [issue](https://github.com/m-i-n-a-r/axiris/issues)! For bugs, the Axiris version (Settings > About) and your phone model help a lot.
