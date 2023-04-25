# Crochet Markdown Syntax

The instructions must be run such that all imports and pattern sections come before the global rules.

All values will be printed in the order in which they are defined. This applies to both sections,
like imports, pattern sections and global rules, as well the order of arguments within each
section, like title, text, image, space, and so on.

There must be a `,` written after each argument inside a section.

The imports and pattern sections will be printed in the order in which they are defined.

Comments can be included using `#`.

An example program can be found [here](https://github.com/hmc-cs111-spring2023/artifact-georgia-reb/tree/main/Example%20Programs),
and a starter program can be found [here](https://github.com/hmc-cs111-spring2023/artifact-georgia-reb/blob/main/starter.cromd).

# Running a Program

Before running a crochet markdown language, you must have downloaded
python version 3.10+ and the libraries funcparserlib, typing, sys and os.

Crochet markdown files end with `.cromd`.

In order to run a program, clone the repository, and run the command:
```
python3 compiler.py filename.cromd
```
replacing `filename.cromd` with the name of your crochet markdown file.

This command will produce and open a pdf output file for you.

For this command to work, you must have the `compiler.py`, `parser.py`, `cromdDefinitions.py` and all
of your `.cromd` files in the directory that you are in.

# Import

Given the path to a `.cromd` file, it imports the contents from that file to be included in the printing of the current file.

`import: "TitlePage.cromd"`

# Pattern Sections

## Title Page

Required arguments:
* title
  * Pass in a string containing the title.
  * `title: "Crochet Pattern Title",`
* author
  * Pass in a string containing the author name.
  * `author: "Georgia Klein",`

Optional arguments:
* subtitle
  * Pass in a string containing the subtitle.
  * `subtitle: "Crochet Pattern Subtitle",`
* image
  * Pass in a string containing the path to the image and the size of the image. The size of the image is a number <= 1 that represents what % of the text width the width of the image will be.
  * The image can be a pdf, png, or jpg.
  * `image: {path: "pattern_result_image.png", size: 0.7,},`
* hyperlink
  * Pass in a string containing the text for the hyperlink and a string containing the link.
  * `hyperlink: {text: "Creating a hyperlink here.", link: "https://www.google.com/",},`
* space
  * Pass in a number (integer of float) containing the amount of centimeters of vertical white space to be created in the document.
  * `space: 1,`
* text
  * Pass in text to be written on a new line.
  * `text: "Copyright 2023 of Project Creator.",`

Example program and output:
```
{  
    type: title_page,
    content: {
        title: "Crochet Pattern Title",
        subtitle: "This is an Example Crochet Pattern.",
        space: 2,
        author: "Georgia",
        image: {
            path: "picture_yarn.jpg",
            size: 0.7,
        },
        hyperlink: {
            text: "Image Souce: Brown Sheep Company",
            link: "https://brownsheep.com/wp-content/uploads/2020/01/wildfoote.jpg",
        },
    },
}
```

![](https://github.com/hmc-cs111-spring2023/project-georgia-reb/blob/main/title_page.png)

## Project Details

Required arguments:
* materials
  * Must pass in a string containing the yarn information and crochet hook information. Optionally can include additional materials.
  * `materials: {yarn: "Two balls of chunky yarn that are the same color.", hook: "5mm hook", other: "Polyester fiberfill, safety eyes.",},`
  * The hook parameter can also be the hook function, taking in the U.S. size range letter and producing a string containing the letter and the mm size it corresponds to. The size ranges come from the [Craft Yarn Council website](https://www.craftyarncouncil.com/standards/hooks-and-needles) and includes the letters B, C, D, E, F, G, H, I, J, K, L, M, N, P, Q, S, T, U, and X.
  * `materials: {hook: hook("D", ),},`
* abbreviations
  * The abbreviations can be custom written or loaded through the populate_abbreviations function.
  * For each custom abbreviation, you pass in the abbreviation as the term, and the definition as the text.
  * For the populate_abbreviations() you must pass in all relevant abbreviations. The function will automatically format and write the abbreviation definitions for you. Abbreviations come from the [Craft Yarn Council website](https://www.craftyarncouncil.com/standards/crochet-abbreviations). Abbreviations for some common steps will include links to videos about how to implement the step (TODO add this to my definitions!).
  * `abbreviations: {custom: {term: "sc", text: "single crochet stitch",}, load: populate_abbreviations("dc", "ch", "inc",),"`

Optional arguments: notes, size, skill-level, custom (this allows you to create a custom section) and image.
* For notes, size, and skill-level, just pass in the content.
  * `notes: "Use a stitch marker to mark the beginning of each round.",`
* custom
  * Must pass in a header string and content string.
  * `custom: {heading: "Contact Info", text: "gklein@g.hmc.edu",},`
* image
  * Pass in a string containing the path to the image and the size of the image. The size of the image is a number <= 1 that represents what % of the text width the width of the image will be.
  * The image can be a pdf, png, or jpg.
  * `image: {path: "pattern_result_image.png", size: 0.7,},`

Example program and output:
```
{
    type: project_details,
    content: {
        materials: {
            yarn: "Two balls of chunky yarn that are the same color.",
            hook: hook("E",),
            other: "Polyester fiberfill.",
            other: "Saftey eyes.",
        },
        abbreviations: {
            custom: {
                term: "sc",
                text: "single crochet stitch",
            },
            load: populate_abbreviations("dc", "ch", "inc",),
        },
        size: "Final product is 5in tall and 3in wide.",
        skill-level: "Intermediate-advanced crochet skills.",
        custom: {
            heading: "Contact Information.",
            text: "gklein@g.hmc.edu",
        },
    },
}
```

![](https://github.com/hmc-cs111-spring2023/project-georgia-reb/blob/main/project_details.png)

## Pattern Section

Required arguments: There must be at least one heading and list in a pattern section.
* heading
  * Pass in a string containing the heading for a section.
  * `heading: "Body",`
* list
  * Pass in each item of the list. The item can either be just text, or, in order to have an instruction repeat for multiple lines, the item can contain both the number of times the instruction should be repeated and the instruction as text.
  * To repeat an instruction for multiple lines, use the items argument, passing in the number of times the instruction should be repeated, and the text for the instruction.
  * Each list starts at 1.
  * `list: {text: "Make 6 sc into a magic ring.", text: "Increase in each st around.", items: {lines: 3, text: "sc in each st around.",},},`

Optional arguments:
* image
  * Pass in a string containing the path to the image and the size of the image. The size of the image is a number <= 1 that represents what % of the text width the width of the image will be.
  * The image can be a pdf, png, or jpg.
  * `image: {path: "pattern_result_image.png", size: 0.7,},`
* space
  * Pass in a number (integer of float) containing the amount of centimeters of vertical white space to be created in the document.
  * `space: 1,`
* text
  * Pass in text to be written on a new line.
  * `text: "The image above shows the completed arm.",`

Example program and output:
```
{
    type: pattern_section,
    content: {
        heading: "Body",
        list: {
            text: "Make 6 sc into a magic ring.",
            items: {
                lines: 3,
                text: "sc in each st around.",
            },
            text: "Increase in each st around.",
        },
    },
}
```

![](https://github.com/hmc-cs111-spring2023/project-georgia-reb/blob/main/pattern_section.png)

## Assembly

Required arguments: There must be at least one heading and list in an assembly section.
* heading
  * Pass in a string containing the heading for a section.
  * `heading: "Body",`
* list
  * Pass in each item in the list as text.
  * `list: {text: "Attach the hands to the arms.", text: "Attach the arms to the body.", text: "Attach the legs to the body.",},`

Optional arguments:
* image
  * Pass in a string containing the path to the image and the size of the image. The size of the image is a number <= 1 that represents what % of the text width the width of the image will be.
  * The image can be a pdf, png, or jpg.
  * `image: {path: "pattern_result_image.png", size: 0.7,},`
* space
  * Pass in a number (integer of float) containing the amount of centimeters of vertical white space to be created in the document.
  * `space: 1,`
* text
  * Pass in text to be written on a new line.
  * `text: "The image above shows the completed arm.",`

Example program and output:
```
{
    type: assembly,
    content: {
        heading: "Body",
        list: {
            text: "Attach the hands to the arms.",
            text: "Attach the arms to the body.",
            text: "Attach the legs to the body.",
        },
    },
}
```

![](https://github.com/hmc-cs111-spring2023/project-georgia-reb/blob/main/assembly.png)

# Global Rules
All global rules are optional.

For the color arguments, the allowed colors are "red", "green", "blue", "cyan", "magenta", "yellow", "black", "gray", "white", "darkgray", "lightgray", "brown", "lime", "olive", "orange", "pink", "purple", "teal", "violet".

* page_color
  * Pass in a color for the page background to be colored to.
  * `page_color: "lightgray",`
* text_color
  * Pass in a color for the text to be colored to.
  * `text_color: "brown",`
* headers_color
  * Pass in a color for the heading texts to be colored to.
  * `headers_color: "magenta",`
* text_size
  * Pass in a text size schema, the options are small, medium and large.
  * `text_size: "large",`
* page_numbers
  * Pass in a page number style.
  * Allowed styles include:
    * "arabic": use Arabic numerals (1, 2, 3, ...)
    * "alph": use lowercase letters (a, b, c, ...)
    * "Alph": use uppercase letters (A, B, C, ...)
    * "roman": use lowercase roman numerals (i, ii, iii, ...)
    * "Roman": use uppercase roman numerals (I, II, III, ...)
  * `page_numbers: "arabic",`
  * Note that the page number rules will not be impacted by the coloring and size rules, they have a default size and are always black.

Example program and output:
```
global_rules: {
    page_color: "lightgray",
    text_color: "olive",
    headers_color: "magenta",
    text_size: "large",
    page_numbers: "arabic",
}
```

![](https://github.com/hmc-cs111-spring2023/project-georgia-reb/blob/main/global_rules.png)