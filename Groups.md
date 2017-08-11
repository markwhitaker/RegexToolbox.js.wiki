## Contents

 - [Overview](#overview)
 - [Grouping elements for quantifiers](#grouping-elements-for-quantifiers)
 - [Remembering parts of the match](#remembering-parts-of-the-match)
 - [Nesting groups](#nesting-groups)
 - [Methods](#methods)

## Overview

Groups are used in a regex for one (or both) of two purposes:

 1. To group a number of [elements](Elements) together so a [quantifier](Quantifiers) can be applied to the whole group.
 2. To "remember" part of the text matched by the regex so we can extract it later by indexing into the object returned by `RegExp.exec()`.

## Grouping elements for quantifiers

Grouping for quantifiers is pretty self-explanatory. A quantifier passed to the `endGroup()` method will apply to the whole group. For example, this is a very simple regex to match a normal sentence:

````javascript
var regex = new RegexBuilder()
    .startGroup()
        .wordCharacter(RegexQuantifier.oneOrMore)
        .whitespace(RegexQuantifier.oneOrMore)
    .endGroup(RegexQuantifier.oneOrMore)
    .wordCharacter(RegexQuantifier.oneOrMore)
    .text(".")
    .buildRegex();
````

## Remembering parts of the match

Say we want to match a person's name (two consecutive words each beginning with a capital letter) and then greet them by their first name, we could build a regex like this:

````javascript
var regex = new RegexBuilder()
    .wordBoundary()
    .startGroup()
        .uppercaseLetter()
        .lowercaseLetter(RegexQuantifier.oneOrMore)
    .endGroup()
    .whitespace()
    .uppercaseLetter()
    .lowercaseLetter(RegexQuantifier.oneOrMore)
    .wordBoundary()
    .buildRegex();
````

We can then extract the first name from a successful match like this:

````javascript
var match = regex.exec(inputString)
if (match !== null)
{
    var firstName = match[1];
}
````

Note that `match` is indexed from 1, not 0. For reasons documented elsewhere, `match[0]` will return the whole matched string.

## Nesting groups

As with raw regexes, `RegexBuilder` allows you to nest groups to arbitrary depth. If you use capturing groups, `match[1]` will refer to the first _started_ group, and so on. For example:

````javascript
var regex = new RegexBuilder()
    .wordBoundary()
    .startGroup()                          // start of group 1
        .startGroup()                      // start of group 2
            .uppercaseLetter()
        .endGroup()                        // end of group 2
        .lowercaseLetter(RegexQuantifier.oneOrMore)
    .endGroup(RegexQuantifier.oneOrMore)   // end of group 1
    .wordBoundary()
    .buildRegex();

var match = regex.exec("sorry Dave, I can't do that");
if (match !== null)
{
    var name = match[1];     // "Dave"
    var initial = match[2];  // "D"
}
````

## Methods

|Method|Description|Raw regex equivalent|
|:---|:---|:---|
|`startGroup()`|Start a group which can be extracted later by indexing into the object returned by `RegExp.exec()`.|`(`|
|`startNonCapturingGroup()`|Start a group which _cannot_ be extracted later from the object returned by `RegExp.exec()`. This can be useful if you have more than one group in a regex, and you don't want to a group that's purely for quantifiers to disrupt the indices of your capturing groups.|`(?:`|
|`endGroup()`|End the current group (the innermost group in the case of nested groups), optionally specifying a quantifier for the group.|`)`|