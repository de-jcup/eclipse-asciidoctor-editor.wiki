The optional plugin **Asciidoctor converter** is an AddOn which provide possibilities to convert a selected file or even all convertable parts of an selected folder into `.adoc` files.

The feature is introduced together with `Asciidoctor Editor V1.4.0`

## Convertable formats
Currently only markdown is supported. Files must be named `*.md` to be convertable, conersion is done with usage of https://github.com/bodiam/markdown-to-asciidoc

## Versioning
The plugin is independant and so got a own version number (but still major.minor.hotfix).
It's deployed with asciidoctor version to bintray. 

For git tagging the pattern "$major.minor.hotfix-converter" is used. So first version was "1.0.0-converter" tagged and can be found in releases.