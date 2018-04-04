_Note: As a general guide, the project will generally base its conventions on the Microsoft C# Coding Conventions:_ 
<https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/inside-a-program/coding-conventions>

# Coding Conventions C# Battleships
By having a uniform coding standard, it aims to make the code a more consistent experience for all who interact with it.
Throughout the project, the following coding standard will be used.

## Naming Conventions
### General Rules
* Use full words not abbreviations
* Identify fields by using an underscore at their beginning
    * `_name`
### Capitalization
* PascalCase will be used for all identifiers except variables (and similarly parameters), which will use camelCase instead.
### Words
* Use of Case will identify a new word in multi-word identifiers, instead of underscores or hyphens. i.e. `GameState` not `game-state`

## Layout
### General Rules
* One statement per line
* One declaration per line
* Aim for ordering classes as Fields, Properties, Constructors, Methods
* Use Parentheses to clarify expressions (brackets like `()`)
* Adhere to a maximum of 80-characters per line
* For multi-line braces, each brace will be on its own line.
### White-space
* White-space will use spaces not tabs (4 spaces per level of indentation)
* Use a space between operators
* At least one blank-line between Properties, Constructors, Methods
* Use one block (i.e. 4 spaces) for multi-line parameters or arguments etc.
### Comments
* Comments will be on their own line
* Comments will precede what they are commenting
    * `// Declare i as an integer with value 0`
    * `int i = 0;`
* Include a space between the comment and the comment delimiter
* Tags may be used and will be:
    * BUG: a known bug
        * `// BUG`
    * FIXME: marks as correction required
        * `// FIXME`
    * HACK: marks a poor implementation that might warrant rework
        * `// HACK`
    * TODO: marks a work-in-progress
        * `// TODO`
    * <https://en.wikipedia.org/wiki/Comment_%28computer_programming%29#Tags>

## Variables
* Make variable declaration explicit

## Expressions
### General Rules
* Use conditional && (and) and || (or) for conditions to make use of short-circuit evaluation
    * as opposed to operators & and |