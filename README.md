# NoSlowAnimations

A jailbreak tweak for iOS 7, 8 and 9 that speeds up the system animations.

I wrote it after updating to iOS 7, when opening and closing apps felt much slower than it had on iOS 6.

> **Archived.** This repository is kept for history. It only runs on jailbroken iOS 7 to 9 devices and is no longer maintained.

## What it does

- Sets SpringBoard's animation speed to a value you choose with a slider in the Settings app.
- Shortens the screen fade when locking and unlocking.
- Shortens how long system HUDs, such as the volume indicator, stay on screen, with a minimum so they stay readable.

It hooks `SBAnimationFactorySettings` on iOS 9 and `SBFAnimationFactorySettings` on iOS 7 and 8, and picks the right one at launch from the CoreFoundation version.

## Project layout

- `Tweak.xm`: the tweak, written in [Logos](https://theos.dev/docs/logos) for [Theos](https://theos.dev)
- `NoSlowAnimationsSettings/`: the preference bundle for the Settings app
- `control`: package metadata

The toolchain and SDKs it targets are long out of date, so treat the code as a reference rather than something to build.

## License

[MIT](LICENSE)
