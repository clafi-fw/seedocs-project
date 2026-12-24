# Syntax

The words that do not fit above a declaration.

## TokenKind

**A kind is what one line shows:**

- a keyword by its spelling
- a function by the parenthesis after it
- a property by its colon
- a type by a table or by its capital

A local and a member, or a parameter and a field, look alike on a line and get no kind of their own.

The default token stream leaves ordinary identifiers and whitespace between tokens.

## TokenMode

`lexLine`, `visitTokenLines` and `visitTokens` take an optional final argument.
`Highlighting` is the default. `WithIdentifiers` also emits ordinary identifiers as
`TokenKind::Plain`. An escaped Pascal name includes the leading `&` in its range, so
`&begin` remains distinct from the keyword `begin`. The mode leaves the ranges and
kinds of highlighted tokens unchanged.

## visitTokenLines

**The callback receives a line, its source offset and its tokens.** Token ranges start from
the beginning of that line. A line feed ends the line. The lexer keeps its state across
lines and reuses the token buffer after each callback. When a token starts at position zero
in a mode carried from the previous line, `carriedMode` is true. In a multiline C++ attribute
this distinguishes its opening brackets from brackets inside a continued string or comment.

## visitTokens

**The ranges refer to the whole source.** Copy a token to keep it after the callback.
The text between adjacent ranges is plain text.

## LineState

- `Mode::Normal` (0) - ordinary source.
- `Mode::BlockComment` (1) - `aux` is the index of the open comment rule.
- `Mode::FirstLanguageMode` (8) and up - the language's own. A line starting in one goes to the
  hook first.

**A state is four bytes**, so a raw string's delimiter goes in the StateStrings, and `text` holds
its id.

## Inks

**An ink names a color rather than stating one**, so one table holds in light and dark themes.

**A kind left at `Ink{}` is drawn as plain text** and states no color span. A new table leaves
every kind there.

defaultInks, the framework's table, inks every kind but Plain. Operators and punctuation stand a
grade behind the text.

## Language

**Select Syntax to use the lexer on its own.** List `Syntax` in `<target>.bricks.txt`. Import
`ClaFi.Core.Syntax.Lexer` for Language and lexLine, and `ClaFi.Core.Syntax.Languages` for the
language definitions. Both CodeView and CodeEditor include Syntax.

Use `Syntax::Languages::PascalPreview` for detection, coloring and folding in a viewer.
`Syntax::Languages::Pascal` adds the declaration and parameter readers and the indent rule.

**A Language is a few views over constants**, so it is passed by value and stays valid while the
constants do. Syntax::Languages holds the framework's own.

- **The tables** list keywords, types and constants, the comment and string delimiters, and the
  operator and punctuation characters. A name no table lists may still be a type - see TypeRule.
- **The hook** reads what a table cannot - a raw string, a preprocessor line, an XML tag. See Hook.
- **The detector** says how sure the language is of a text. See Detector.
- **BlockReader** identifies the blocks CodeView can fold. CodeEditor also uses
  DeclarationReader, ParameterReader and IndentRule.
- **`routineWords`** lists the words that open a routine's header, so a header's own brackets are
  not read as a call.
- **`nameEscape`** is zero unless the language allows a prefix that turns a keyword into an
  identifier. Pascal uses `&`. It belongs to the range only before a valid name start.

**Every table is sorted by code unit**, since a name is looked up by bisection. With `ignoreCase`,
as in Pascal, the tables are written in lower case. A lower-case table sorted by code unit is
sorted case-folded too, so one bisection reads it either way.

For Pascal source, `Syntax::pascalStringEnd(text, at)` takes the position of the opening
quote and returns the position after the closing quote. It skips doubled quotes and returns
the text length for an unterminated string. `Syntax::k_pascalParameterModifiers` lists the
modifiers accepted at the start of a parameter group.

## TypeRule

**A prefixed capital outranks a call**, so `TButton(Sender)` reads as a cast and TButton as a Type.
A leading capital says less, and a name before a parenthesis stays a Function.

## Claim

- **Possible** is what the plain-text language, `Languages::Text`, answers for any text.
- **Likely** - a shape another language could share: an object in brackets, a tag, a key and its
  equals sign.
- **Certain** - a signature no other language spells: a header, a declaration, the standard
  namespace.

**A detector that sees no evidence answers None**, never Possible. Possible would tie with the
plain-text language, and a tie goes to the language listed first.

## Detector

**A detector gets the text alone.** A file's extension, a format's name or a MIME type is the
caller's to settle before asking.

**The C++ and Pascal detectors use the lexer.** Comments and quoted text supply no language
evidence. The detectors still recognize compiler directives.

## pastMatchingParenthesis

The opening offset must point to a parenthesis in C++ code. The result is the position after
its matching close, or `std::wstring_view::npos` for an invalid opening or a missing close.
Parentheses in comments and literals do not count.

## detect

**Put `Languages::Text` in the list** and it answers for whatever no other language claims, so the
caller needs no fallback of its own. A language with no detector is never detected, and is only
picked by hand.

## Hook

**To claim a position**, a hook emits its tokens, moves `index` past them and answers true. A true
answer that moved nothing makes the lexer throw.

**To pass**, a hook leaves `index` where it was and answers false. The tables are asked next.

**A mode carried across lines** goes in `state.mode`, from `Mode::FirstLanguageMode` up. A line in
such a mode goes to the hook at every position, and the hook must claim each one.

## Scan

**A hook emits through `emit`.** A pass over a whole document leaves `tokens` null and asks only
for the state each line ends in, so a hook still moves `index` and sets `state`.

## StateStrings

**A hook interns a string with idOf** - a raw string's delimiter - and keeps the id in
`LineState::text`. stringOf reads it back on the next line. Ids start at one, so a `text` of zero
holds no string.

## LineStates

**An edit costs the lines it reaches.** applyEdit re-lexes until a line starts in the state it
already had - for a key press, the next line. A block comment opened above ten thousand lines
re-lexes those lines, once.

applyEdit takes the `replaced` and `insertedLength` of a TextEdit as they are.

**Tokens are lexed on each call.** tokensOf lexes the line from its stored state, and nothing keeps
the tokens.

## CompletionEntry

`isRoutine()` identifies functions and procedures. An indexed property can also return a
type in a bracketed expression.

**The host fills the list** from its own language files, and the framework reads none. A file
states a kind by its word, which completionKindOf reads in any case.

**Members go one level deep.** A Class entry carries its parent's name, its methods and its
properties, and those carry no members of their own.

**The list is the host's.** A box refers to it and copies nothing, so the host keeps it alive.

## completionContextAt

The word runs back from the caret over the language's name characters. It includes a leading
name escape, so completing `obj.&be` replaces `&be` and keeps `obj` as the subject.

- **A word must open as a name**, so a caret after `10` has an empty word.
- **A dot means a member** after a name that is not a number, or after a call's or an index's
  closing bracket. A range's second dot and a decimal point mean none.

## matchesCompletionPrefix

**The case rule is the language's** - any case with `ignoreCase`, the exact case without it.
completionNameLess sorts by the same rule, so an exact match lists ahead of the longer names it
begins.

## completionBlocked

A caret right at the end of a comment or a string counts as inside it.

## completionSubject

The subject is read back from the dot, on the caret's line only.

- A link is a name, with a call's or an index's brackets after it stepped over. A bracket inside a
  comment or a string counts for nothing.
- A dot before the name links it to the name before. A range's two dots end the chain.

Spaces and tabs can separate the name, its brackets and the dot. For `foo (x) . bar [1] . M`,
the subject contains `foo` and `bar`. Completing `M` replaces only that word.

A grouped expression or a chain whose root is on the line above leaves the subject unknown.

## completionMemberClasses

- **The root** is a name the text declares, in force at the caret - the innermost of several -
  read by its declared type. Failing that, it is a name the host offers. A class answers itself,
  so a class name and a cast to it both answer the class. Any other entry answers its type.
- **Each later link** is the member of that name its class states - the class's own ahead of a
  parent's - read by its type.
- **Brackets after a link**: a routine and a property answer their type through them - a call's
  result, an indexed property's element. Any other name with brackets answers no type.

**A type naming no class of the list leaves the subject unknown**, and no member is listed. The
answer holds each parent once, so a parent named in a loop ends the walk.

## Declaration

A box lists these ahead of the host's names - a script's variables, constants and parameters
before the library it is written against.

- `entry.type` is set where one name spells the type, and empty for `array of Integer`.
- `entry.signature` is the full declaration for the tooltip, with whitespace collapsed.
- A global's `scope` is the whole text, and its `depth` is zero.

## DeclarationReader

**A reader takes the whole text on every call**, and answers a fresh list. A box adds the names to
its completion list.

**The Pascal reader** reads the declaring part of the language. A comment, a string or a compiler
directive declares nothing.

- Sections: const, resourcestring, var and threadvar, at every level.
- A header's parameters with their modifiers, an inline var or const inside a block, and the
  variable of a `for var`.
- A routine's own name, as a Function or a Procedure. Its signature is the whole header, and a
  function's type is its result type. It is in force everywhere at the top level, and inside the
  enclosing routine when nested.
- A routine's parameters, its locals and a function's Result, one depth deeper. They are in force
  from the header to the routine's closing end. A routine still being written reaches the text's
  end.

The Pascal reader passes over:

- A method's implementation, its name qualified by its class.
- A name's second header. A forward and its body, or an interface's header and the
  implementation's, declare the name once, with the first header.
- The parameters of a header alone - in a unit's interface part, a forward, an external.
- A type section. It is read so that the fields and methods inside a class, record, object or
  interface body are not taken for declarations.
- An entry before it has its shape - a name with its colon, comma or equals sign. A name being
  typed at a section's end is no declaration yet.

## ParameterReader

A box marks the parameter being written in the tooltip over a call.

**The Pascal reader** skips leading attributes and reads a routine's round brackets or an
indexed property's square brackets. It returns names in call order. An unfinished list
is read up to the end of the supplied text.

## PascalParameterGroup

Use `pascalSignatureGroups(signature, &openingBracketOffset)` for a declaration. The optional
output gives the opening bracket's position or the signature length if there is no list. Use
`pascalParameterGroups(parameters)` for the text between the brackets.

Each range refers to the supplied text. A group includes its attributes and default expression.
Its names appear in call order. For `const A, B: Integer`, the modifier is `const` and the
type is `Integer`. The type range excludes the default. Absent parts have empty ranges.
The reader skips over quoted strings, comments and nested brackets inside the group.

## SignatureParameters

`openingBracketOffset` is the offset of the opening bracket in the signature or the signature
length when the list is absent. `nameRanges` contains one range per parameter, in call order.
Check the argument index against the number of ranges before indexing the list.

## CompletionCall

`openingLineIndex` and `openingBracketOffset` locate the opening bracket. Count the offset from
the start of that line. `argumentIndex` identifies the argument at the caret. All three values
start at zero.

## enclosingCallAt

The walk goes back from the caret, over the lines above, to the bracket left open. On the way it
counts the brackets closed and the commas at the caret's depth. A bracket, a comma or a semicolon
inside a comment or a string counts for nothing.

What is before the open bracket decides:

- **A name** - a chain of names and their brackets, read as a member's subject is - is the routine
  called. Spaces and tabs can separate the name from the opening bracket. The commas counted
  give the argument.
- **A name after one of the language's routineWords** - a header's own list - ends the walk with
  no call.
- **Anything else** - an operator, a keyword such as if or not - groups an expression, with commas
  of its own. The walk goes on outward and counts again.

**A semicolon or a brace at the caret's depth** is the statement's start, and the walk ends there
with no call. Until then it reads on above the caret's line, so a call may span lines. A caret
inside a string still has the call around it.

## resolveCallee

- **A single name** is one the text declares, in force at the caret - the innermost of several, of
  any kind, so a variable of the routine's name shadows it. Failing that, it is one the host
  offers, of any kind.
- **A chain** is a member. The links before the last are its subject, resolved as
  completionMemberClasses resolves one. The last is the member of that name its classes state.

A subject of a class the list lacks, or a name nothing states, answers null.

## TitleBlock

A GrandSmeta macro opens with lines such as `//#DocTypes = Smeta, ObjSmeta`, its prefix `//#`.

**The block ends at the first line of source.** It is the run of lines the text opens with while
each holds only comments and blanks. A key's line past it states nothing.

**The block is the host's**, like the completion list. A box refers to it and copies nothing.

## TitleEntry

**Use each range against the original source.** The line covers the prefix and any line
ending. The key and value exclude surrounding spaces, tabs and no-break spaces.

The titleEntries function reads the leading comments and blank lines in source order. The
prefix must start the line outside any continued comment. An entry needs a key and an equals
sign. The value can be empty or contain further equals signs. Repeated keys remain separate.

## TitleKey

`Syntax::titleKeyNamed(language, block, name)` returns the first declared key matching the
name under the language's case rules, or null. The pointer refers to the block's key list.

**A key with no values takes any text**, and nothing is listed for it. Listed values are the known
ones, and the key may take others too - a category of the user's own.

Set `allowsMultipleValues` for comma-separated values. Completion then matches the item at the
caret and skips values already present in the other items.

## TitleCompletionContext

`excludedNames` contains the keys on other lines when completing a key. When completing a list
item it contains the other values on that line. These names are views into the source text.

## titleCompletionContextAt

A title line starts with the block's prefix. Completion starts at the end of that prefix.

- **Key completion** applies through the end of the key name. It excludes keys on other lines.
- **Value completion** applies after the key, optional blanks and an equals sign. The key must
  declare a list of values. Other separators, including `:=`, disable completion.
- **In a list**, the value is the text between the commas around the caret. The values of the
  line's other items are left out.
- **For a key taking one value**, the value is the whole text after the sign, so a value holding
  blanks - a category of several words - matches whole.

The blanks are the space, the tab and the no-break space. The case rule is the language's. The
names left out are views into the text, valid while the text is.

## IndentRule

**A rule works from the columns of the lines above**, as a writer places a line by hand, so a text
indented in any style keeps its own.

**A line starting inside a comment or a string skips the rule.** lineIndent gives it the column of
the nearest line above holding text, since its words are not the language's.

**The Pascal rule is Borland's style**, read back over the words of the lines above, with the
comments, strings and directives left out.

- A line is one level in after a begin, a try, a case's of, a repeat, an asm, a record, and a
  class, interface or object with a body.
- end and until align with the line of the opener they close, found by matching every block and
  bracket between.
- except, finally and the visibility words align with their block's opener, and indent what
  follows them.
- else aligns with the if its then pairs with, or with its case after a branch's semicolon.
- A then or a do at a line's end indents the next line alone. The line after that statement
  returns to where the statement started, however many thens it ran through.
- A begin under a then or an else aligns with the statement's start.
- A var, const, type or uses section indents its entries. The next section word, a begin or a
  routine's header closes it and aligns with the section's word. A uses clause closes at its own
  semicolon.
- A routine's header aligns with the routine closed before it. Inside a routine still open, whose
  body is to come, it is one level in - a nested routine.
- A unit's parts are at the file's column. A unit's interface headers and a class's members align
  with those before them.
- A statement running past its line is one level in from where it started. The items of a bracket
  opened on an earlier line align with the first item.

## bracketIndent

- A line takes the column of the nearest line above holding text, one level in where that line
  leaves a bracket open. Where it closes an earlier line's bracket instead, the line goes back to
  that earlier line's column.
- A line opening with a closing bracket takes the column of the line holding its opener.
- If the last bracket on the line is `{` or `[`, `blockClosingText` holds the closing bracket.

**Only punctuation counts**, so a bracket inside a comment or a string is ignored. C++, JSON and
ClaFi are placed this way. A text in no language keeps the column of the line above.

## detectIndentUnit

- **Tabs**, where more lines open with a tab than with a space.
- **Otherwise the step taken most often** between the indents of two lines in a row. A step of one
  is an alignment, and no step at all answers nothing.

## IndentUnit

**A tab is four columns** - the layout's own tab stop - whatever `width` is.

Use `nextTabStop(column, width)` from `ClaFi.Core.System.UiTypes` to advance to the next
column divisible by the width. The default width is four. Zero leaves the column unchanged.

## columnAt

**A tab advances to the next stop by default.** Choose `TabWidth::Fixed` to add the same
width for each tab. The fourth argument sets the starting column of a fragment. With a
width of four, a tab at column one reaches column four at the next stop or five at fixed width.

## LineInterval

`Syntax::IndentLines::coveredLines(range)` returns the first and last line numbers, both
inclusive. An empty range covers the caret line. A nonempty range ending at the start of
a later line excludes that line.

## Pascal routine directives

`k_pascalRoutineDirectives` lists the directives that can follow a routine header.
`k_pascalBodylessDirectives` contains `external` and `forward`. Both tables use sorted
lowercase names for `isListedNoCase`. The reader decides where a directive can occur.

## IndentEdit

**Each edit is one undo step.** breakEdit, realignEdit, shiftEdit, reindentEdit and pasteEdit
each answer a single replacement. What each key does in a box is under CodeEditor.

## BlockReader

A box draws its indent guides down the blocks a reader answers - see IndentGuides. **A reader
covers the whole text**, and answers only blocks that span lines. Set
`SourceBlock::openingTag` to the range of the opening bracket or keyword within its line.
CodeView includes that range in the hover area when it ends at the ellipsis.
Set `SourceBlock::closingTag` to the text CodeView draws after the ellipsis when folded.
Include any closing punctuation that belongs with the bracket or keyword, as in `};` or `end;`.

**Check the text after each closing marker.** Append multiline blocks in closing order.
Call `keepLineForTrailingText(blocks, line, text)` before appending the next block and
at the end of the line. Pass the text after the marker and its punctuation, up to the
next matched closer or the end of the line. If that text contains more than whitespace,
the call sets `keepClosingLine` on blocks already closed on that line. A block that
closes later on the same line still folds around its contents.

**The Pascal reader** walks the text forward over the words the indent rule reads.

- A block opens at begin, try, case, repeat, asm, record, initialization, and a class, interface
  or object with a body.
- It closes at the end or until that matches it.
- A record's variant part belongs to the record: its case is closed by the record's own end.

**The XML reader** pairs each end tag with the nearest open element of the same name and
case. An unpaired tag such as `<img>` in an HTML fragment leaves the enclosing element
foldable. The reader ignores markup inside comments, CDATA sections and processing instructions.

Self-closing tags and elements that end on the opening line have no chevron. They keep
the line visible when they follow a closing tag on that line.

## sourceBlocks

**Blocks that open on the same line share a fold.** sourceBlocks groups the blocks found by
the language's reader or by bracketBlocks and returns the folds in opening line order.
The `openingTag` spans the first through the last opening marker.

**A closing line with trailing text stays visible.** This includes comments, statements
and other blocks. The fold's `closingLineIndex` still refers to that line.
With `keepClosingLine` set, `hiddenLines()` ends just before it.
Only closing text from hidden lines appears beside the ellipsis. If both lines of a
two-line block stay visible, sourceBlocks omits that fold.

**The closing text runs from the innermost block out.** CodeView shows adjacent brackets or XML
tags together and separates closing words with a space, as in `end; end.`. The outermost block
keeps its trailing punctuation. Commas between hidden items are omitted.

**A fold can hide an expanded parent's closing line.** To collect the parents that close
there, declare `ParentBlocksByClosingLine parents` and pass `&parents` as the third argument
to `sourceBlocks`.
The call replaces the contents of `parents` and indexes the blocks by closing line.

CodeView calls `foldClosingTag(block, parents)` for each visible fold marker. It combines the
block's `closingTag` with the closing text of those parents. If a JSON array opens above an
object and both close on the same line, folding the object shows `{ ... }]`. Folding the
array shows `[ ... ]`.

## bracketBlocks

**Parentheses are matched too**, so a brace inside a call's arguments pairs with its own closer. A
parenthesis spanning lines is a statement running on, and opens no block.

**Only punctuation counts**, so a bracket in a comment or a string is ignored. C++, JSON and ClaFi
are read this way. JSON objects and arrays form blocks when their delimiters span lines.
In ClaFi a single `[` as the value opens a section or sequence. A value of `[[` is text.
Plain text has no blocks.
