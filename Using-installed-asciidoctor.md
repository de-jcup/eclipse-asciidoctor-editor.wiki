Asciidoctor editor plugin comes with an embeded variant of asciidoctor which works out of the box but is a little bit old.

When you want to have a newer ascidoc variant or you want to use custom templates or extensions this is not possible with embedded instance.

To provide this with [Issue 147](https://github.com/de-jcup/eclipse-asciidoctor-editor/issues/147) in Version 1.2.0 the preferences contain the possiblity to use installed asciidoctor variant:
(See [how to install native asciidoctor](https://github.com/de-jcup/eclipse-asciidoctor-editor/wiki/FAQ#how-can-i-install-native-asciidoctor) for installation details)

![Preferences for installed asciidoctor usage](https://user-images.githubusercontent.com/11644753/46865889-74948a80-ce1f-11e8-889c-6fde83d4331d.png)

Error output from installed asciidoctor instance will appear in Asciidoctor Console:
![Console ouptput on errors](https://user-images.githubusercontent.com/11644753/46732821-d671ba80-cc8e-11e8-916f-e5610b18ad99.png)

**Be aware**: when you change the settings in preferences already opened editors will still use embedded variant, so you have to close them if you want to have the change.