This page will be an explanation of all the different commands.

# Order of Instructions

The instructions must be run such that all imports and pattern sections come before the global rules. (TODO maybe change this so global rules come first?)

The imports and pattern sections will be printed in the order in which they are defined.

# Import

Given the path to a `.cromd` file, it imports the contents from that file to be included in the printing of the current file.

Example:

`import: "TitlePage.cromd"`

# Pattern Sections

## Title Page

Required arguments:
* title
  * Pass in a string containing the title.
  * `title: "Crochet Pattern Title"`
* author
  * Pass in a string containing the author name.
  * `author: "Georgia Klein",`

Optional arguments:
* subtitle
  * Pass in a string containing the subtitle.
  * `subtitle: "Crochet Pattern Subtitle",`
* image
  * Pass in a string containing the path to the image.
  * The image can be a pdf, png, or jpg. TODO: check [this](https://en.wikibooks.org/wiki/LaTeX/Importing_Graphics) to confirm the truth
  * `image: "pattern_result_image.png",`
* hyperlink
  * Pass in a string containing the text for the hyperlink and a string containing the link.
  * `hyperlink: {text: "Creating a hyperlink here.", link: "https://www.google.com/",},`
* space
  * Pass in a number containing the amount of centimeters of space to be created.
  * `space: 1`
* copyright
  * TBD

## Project Details

Required arguments: materials, abbreviations

## Pattern Section

## Assembly

# Global Rules