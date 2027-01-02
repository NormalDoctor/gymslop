# Open points

**Not tried on a real device yet**

- Android app: the rest alarm through headphones and with Do not disturb. With the screen locked it rings on the owner's phone (28 December 2026). The four switches on Xiaomi phones, and whether their pages open directly. The camera and the widget work on the owner's phone (31 December 2026). So do the scanner for nutrition tables and "Taken" in the reminder for supplements, on a Xiaomi phone (2 January 2027).
- A QR code from one real phone to another. In the tests the reader gets a tilted, blurred picture and a played-back camera.
- iPhone: everything. Safari's engine passes the tests, but only on Linux.
- The prompt for chatbots: only tried with answers written for the tests, never with a real chatbot.

**Known gaps in the tests**

- Two reminders at the same minute, and the one for food staying quiet after something was logged, are only tried on Android 8 to 12 (`native`). Both had a fault once.
- In the test `plates` the simulated phone with Android 14 often quits, the whole phone and not the app, with 1.0.1 just the same (28 December 2026).
  `emulator.txt` then ends with "The simulated phone is gone." Run it again. Android 15 and 16 didn't do that so far.
- The scanner for nutrition tables was adjusted with the same 65 photos it is measured with. Packs it had never seen came to 37 of 44 right at the first look
  and 40 of 44 after three. The photos belong to other people, so they aren't in this repository.

**Wanted for a later version, not started**

- Android app: a setting for whether zooming is allowed, anywhere in the app. Off by default. The owner often zooms by accident: it happens whenever he
  spreads two fingers, almost anywhere in the app (2 January 2027). The shell sets nothing for zooming so far (`open()` in `Main.java`), and Android's
  documentation says that a WebView then doesn't zoom with two fingers. His does, so try it on a simulated phone first. Places to switch it off:
  `setSupportZoom` and `setBuiltInZoomControls` in the shell, the viewport in `app/index.html`, and `touch-action` in `app.css`. Larger text from the
  phone's settings has to keep working.

**Parked**

- The plates that move, in `later/thematic-plates`.

**Coming up**

- Google's developer verification for apps from outside the Play Store. Worldwide it starts in January 2027 and reaches one country after the other over
  several months. Where it applies, an app that isn't registered can only be installed **or updated** after a setup on the phone that takes a day of
  waiting once, or over a cable (ADB). Registering takes an account in the Android Developer Console, which only the owner can make. The free one needs no
  ID and is for up to 50 phones, whose owners accept an invitation. The full one costs 25 US dollars, needs an ID and has no limit. The free one can
  become the full one later. Google then wants an APK signed with the key, as proof that the package name is ours. Looked up on 28 December 2026 at
  developer.android.com/developer-verification.
