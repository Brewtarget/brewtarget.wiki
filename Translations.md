## General
This page as yet does not have as much info about translations as we'd like.

## Translation Sources
Translation Sources are at https://github.com/Brewtarget/brewtarget/tree/develop/translations.

If you're working on the C++ source code you mostly don't need to worry about these files as they are automatically updated with new strings that need translating by the build process.

Translators should be able to work on these files with [Qt Linguist](https://doc.qt.io/qt-6/linguist-translators.html)

## History
Before it moved to GitHub, Brewtarget source code and project management used to be done on [Launchpad](https://en.wikipedia.org/wiki/Launchpad_(website)).  The [Launchpad Translations](https://translations.launchpad.net/brewtarget/) tools were used for collaborating on translations.  However, this meant jumping through some hoops because Launchpad Translations uses GNU `gettext` Portable Object (`.po`) files, but the code needs Qt Translation Source (`.ts`) files (because we use Qt's native translation management facilities rather than the [GNU translation tools & libraries](https://www.gnu.org/software/gettext/manual/html_node/index.html).  So you needed to do transcoding back and forth.

After moving to GitHub, it made less sense to retain the `.po` files and more sense to work directly on the `.ts` files with the [Qt Linguist](https://doc.qt.io/qt-6/qtlinguist-index.html) tool.