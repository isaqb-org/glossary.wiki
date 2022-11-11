Welcome to the glossary wiki!

## Requirements

* create a complete PDF which we can upload to Leanpub
* create a HTML version on isaqb-org.github.io

## Decisions Nov 11th 2022 (Ben + Gernot)

We will:
* migrate to AsciiDoc (instead of Markdown)
* migrate to our own directory and file structure (and therefore will not be Leanpub-compliant any longer)
* have every term in its own file. Filename is the English term (e.g. `component.adoc`) 
* the folder structure below `\docs` will be as follows:
* refrain from using categories, as these were incomplete and manually defined

```
\docs\0-preamble\ (intro stuff)
     \1-terms\A
     \1-terms\B
     \1-terms\C
     \1-terms\D
...
     \2-translation-tables
     \8-references
     \9-appendices (about iSAQB etc)

```

## Syntax 

### Special notes/comments to terms
Instead of the `D>` within Markdown, we use AsciiDoc admonitions:

```
[NOTE] 
(by Gernot): 
```
### Terms
Terms are heading-level four (`####`)