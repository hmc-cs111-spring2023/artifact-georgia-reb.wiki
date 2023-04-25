This page explains how to write a simple crochet markdown program.

# Starting

Before running a crochet markdown language, you must have downloaded
python version 3.10+ and the libraries funcparserlib, typing, sys and os.

Then, begin by opening a new file with the extension `.cromd`.

In order to run your program, clone the repository, and run the command:
```
python3 compiler.py filename.cromd
```
replacing filename.cromd with the name of your crochet markdown file.

This command will produce and open a pdf output file for you.

For this command to work, you must have the `compiler.py`, `parser.py`, `cromdDefinitions.py` and all of your `.cromd` files in the directory that you are in.

# Title Page

We will begin with creating the project details page.

Copy this code into your file, and fill in the title and author strings.

```
{  
    type: title_page,
    content: {
        title: "",
        author: "",
    },
}
```

# Project Details

Now we will create the project details section.

Copy this code into your file, and fill in the value for the materials and
abbreviations.

```
{
    type: project_details,
    content: {
        materials: {
            yarn: "",
            hook: hook("",),
            other: "",
        },
        abbreviations: {
            load: populate_abbreviations("",),
        },
    },
}
```

For the yarn section, describe what type of yarn is required for the project.

For the hook section, you can either write a string containing a description of the
hook `hook: "5mm hook",` or provide a U.S. size range letter to the hook function 
`hook: hook("G",),`. The size ranges come from the
[Craft Yarn Council website](https://www.craftyarncouncil.com/standards/hooks-and-needles)
and include the letters B, C, D, E, F, G, H, I, J, K, L, M, N, P, Q, S, T, U, and X. 

For the abbreviations section, you can either provide your own custom abbreviations, or
load predefined abbreviations.

For a custom abbreviation, you must provide the term and the text definition:
```
        abbreviations: {
            custom: {
                term: "",
                text: "",
            },
        },
```

For the predefined abbreviations, provide the list of abbreviations used in your
language to the `populate_abbreviations` function, `populate_abbreviations("dc", "sc",)`.
Abbreviations come from the [Craft Yarn Council website](https://www.craftyarncouncil.com/standards/crochet-abbreviations).

# Pattern Section

Now we will create a pattern section. These sections should be repeated, having one
pattern section for each part of your crochet project.

Copy this code into your file, and fill in the heading string and the list.

```
{
    type: pattern_section,
    content: {
        heading: "",
        list: {
            text: "",
            items: {
                lines: 2,
                text: "",
            },
        },
    },
}
```

There are two ways to put values into a list. The first is to pass in a string
to the text argument, which will take up one line in a list.
The second way is to create a set of items, which results in one description that
will be repeated for multiple rows in the crochet project.

For example, the code:
```
        list: {
            text: "Make 6 sc into a magic ring.",
            text: "Increase in each st around.",
            items: {
                lines: 3,
                text: "sc in each st around.",
            },
        },
```
produces the list:
```
1. Make 6 sc into a magic ring.
2. Increase in each st around.
3-6. sc in each st around.
```

# Assembly Section

Now we will create the assembly section.

Copy this code and fill in the heading and list values.

```
{
    type: assembly,
    content: {
        heading: "",
        list: {
            text: "",
        },
    },
}
```

# Additional Information

Congrats, you have created a simple crochet markdown program!

From here, you can add more information to each section, add
global rules, and import code from a different file.

Head on over to the [API page](https://github.com/hmc-cs111-spring2023/artifact-georgia-reb/wiki/API-Reference)
in order to learn how to implement
these additional parts of the crochet markdown language.

You can also look at the [example programs](https://github.com/hmc-cs111-spring2023/artifact-georgia-reb/blob/main/test.cromd)
provided for additional information.