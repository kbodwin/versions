# Versions Extension For Quarto

This extension writes new `.qmd` source files from a main file with tagged
sections of text or code chunks for different versions.

The primary purpose of this filter is to be able to create course materials from one file, but simultaneously generate both source `.qmd` documents for students to use as templates as well as solution documents to share or use for grading.

## Installing

```bash
quarto add kbodwin/versions
```

This will install the extension under the `_extensions` subdirectory.
If you're using version control, you will want to check in this directory.

## Using

To use `versions`, first create your main source `.qmd`.  You may want to consider adding
```
execute:
    eval: false
```

to the YAML, since this qmd will be rendered and you may not want to run all chunks.

Within this qmd, you can wrap text or markdown in a div tag to define which versions should include the text, e.g.

```
::: {.version-A}
This text appears only in version A.
:::

:::{.version-A .version-B}
This text appears in both versions.
:::

```

You can also use code chunk options to mark code chunk versions, e.g.

```
#| version: A
```

or

```
#| version:
#| - A
#| - B
```

### Sub-versions

Naming versions with a `-` is automatically interpreted to mean a sub-version within that version.  For example,

```
::: {.version-A}
This text appears all sub-versions of version A.
:::

:::{.version-A-solution}
This text appears in only the "solution" sub-version of version A.
:::
```

### Version processing options

By default, the new `.qmd` files will have the same name as the original source file.  They will be written to folders named for the versions, e.g., with the examples above your folder structure might look like:

```
├── assignment.qmd
├── A/
│   ├── assignment.qmd
│   └── solution/
│       └── assignment.qmd
└── B/
    └── assignment.qmd
```

You can use the YAML to override file names and file destination directories. You can also set `render: true` to have the `.qmd` be rendered.

Setting `ignore: true` skips writing that version and simply removes its segments from all other versions.  

```
versions:
- A:
    out-dir: "./drafts/"
    out-file: "assignment-A-draft.qmd"
    render: false
    subversions:
        solution:
        render: true
- B:
    ignore: true
```

This would result in the file structure:

```
├── assignment.qmd
├── drafts/
│   └── A/
│       ├── assignment-A-draft.qmd
│       └── solution/
│           ├── assignment-A-draft.qmd
│           └── assignment-A-draft.html
```

## Example

Here is the source code for a minimal example: [example.qmd](example.qmd).

## AI Statement

The entirety of the code in `versions.lua` was written by genAI; specifically, ChatGPT 5.5.  