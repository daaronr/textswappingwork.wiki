#OVERVIEW: this repository will contain various programs we are using and building for ‘document processing and text substitution’ in Python

- 'raw' documents include: markdown, latex, dokuwiki (wiki markup format), stata, and perhaps html and ms word 
- involves applications: pandoc, vim text editor, excel?/google docs?, dokuwiki, latex/beamer, pdf,...


#Project: textswapper program

##Purpose and goals

Description of ‘Spreadsheet of Text substitution’: … user inputs ‘old’ and ‘new’ into a spreadsheet, program applies all of these substitutions to ‘oldfile’ and creates ‘newfile’ with these substitutions.

Examples:

1. replace British with American spellings
2. Replace reference list with updated reference list
3. Updating syntaxes for a newer stata version
4. Changes to a markdown file meant for compiling as beamer slides to make it good for compiling as a latex doc
5. Swaps of typical 'shortcut autocomplete words'

##Further issues:
- Order of swaps will be important
- Program could flag swaps likely to impact later swaps in the list.

 