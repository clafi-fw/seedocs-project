# TextEngine Types

The words that do not fit above a declaration.

## TextStamp

**Two stamps are equal only for one ControlText with no write in between.** Whether two texts say
the same thing is Text::operator==.

**Id zero is no stamp** - the answer for a plain Text. Two such stamps compare equal, so test
named() first.

## EditKind::Replace

**Always a step of its own.** The user drew the boundary it acted on, so it joins no run and none
joins it.

## EditKind::Automatic

The indent a line break brings, the block a paste is moved to, a closer word realigned.

**It joins the step the last edit made** and is undone with it. After a caret move, an undo or a
redo it is a step of its own.

## TextLineColumn

**A line is a paragraph** - what the newlines cut the text into. A line wrapped across several rows
has one number, and the column counts along the whole of it. For the row, see TextLayout::rowStart.

`readout()` formats the one-based line and column as `Ln 1, Col 1` at the start of the text.

## LineWrapMode

**Balanced wrapping keeps the paragraph's line count.** When normal wrapping leaves a short last
line, a narrower width can spread the text more evenly. Each explicit newline ends a paragraph.
Justified paragraphs and paragraphs with tabs or flex spaces use normal wrapping.

## FlexSpace

**minWidth is the gap's width on a full line**, one with no room to spare. To hold the two sides
apart there, state minWidth rather than writing a space beside the gap.

**The gap wraps with the word after it.** A line may break before the gap and never right after
it, so the words it holds at a line's end stand at the end of the next line when they wrap. A
blank written between the gap and the word is a break of its own, and the word wraps alone.

**A measurement fills the gap where the width is stated.** Lines broken at a stated width - see
TextLayout::setBreakWidth - measure the gap as it is drawn, so a hint repeating a cell's lines puts
the words where the cell has them. Measured at no stated width, the gap is its minWidth.

## LineMove

The baseline identifies the original line in its paragraph. The offset moves the line to
its drawn position. When lines collapse, each starts after the preceding line's full
advance, including trailing spaces. A line starting beyond the right edge is hidden.
Drawing, range rectangles and link hits use the same positions.

## LineFade

**Joined text keeps 60% of its original opacity**, even when it fits before the right edge.
LineFade::at finds the fade for a baseline. It sets `joined` for text from a later paragraph
or a wrapped line lifted onto that baseline. LineFade::brush reduces the opacity once, then
applies the edge fade over the width that lineFadeSpan gives for `overrun`.

- **The collapse line** - the last line that fits the box's height - carries the lines below it
  along itself. A gap of a quarter of the next line's height separates paragraphs. All
  following lines count toward the overrun, including those beyond the right edge.
- **A line its native layout trimmed** fades over the whole fade width, since the part it left out
  was never measured.

## lineFadeSpan

**The fade takes the line's color to nothing at the edge.** It covers as much of the line as runs
past the edge, up to `fadeWidth` - the draw passes k_lineFadeWidth, scaled.

## ControlText

**A Text with a stamp** - see TextStamp. A reader tells an unchanged text from a changed one
without reading it. A copy or a move is a new text with an id of its own.

**Every write through ControlText moves the stamp on.** A write through a `Text&` bypasses it,
which is why TextHistory takes a ControlText.

## Text

**A text is its words in runs.** A run is a stretch of characters in one style, with the link it
goes to and the anchor it is, where it has them. The runs follow one another with no gap, so every
character has one style - see Text styles.

**A text is built over a sheet**, the application's where none is given - see StyleSheet. A
wrapper's style name is found there as it is written, and a format's as the text is laid out:

    Text caption{ projectStyles, StyledText{ L"Note", name }, L" saved" };

The sheet outlives the text. A copy, and a text assigned over another, is over the sheet of the one
it copies.

**A paragraph may state a look of its own**, which every line it holds reads - see ParagraphLook.

**Two texts are equal when they are over one sheet, carry the same named styles, and their words
draw alike**: the same characters in the same fields and script levels, with the same links,
anchors, objects and paragraph looks - whichever styles state those fields, and in whatever order
the texts were written.

## Text styles

**The text's own styles, in a sheet over the one the text is built over.** Each run is set in one
of them: a style named none, stating the fields the run sets over a base the text reaches. The text
holds a look once, so two runs drawn alike share a style.

**A style from elsewhere goes by its name.** Where a text is put in another, pasted or selected,
each run's base is found in the receiving text by its name, its own styles first:

- a name the receiving text reaches is that style, which draws the words
- a name it reaches none of comes as a named style of the text's own, a copy of the style based on
  its base as found the same way

**A base its own text does not find by its name** - a style removed from its sheet, or one
standing behind another of its name - lends the run its fields instead, and the words draw as they
did. Text::pieces hands such a run over the same way.

## TextStyle

**A look words are set in, held in a sheet** - see StyleSheet. A named one is a sheet's, found by
its name. One named none is a run's style in a text's own sheet, or the fields a wrapper or a
format states.

**A style states the fields it sets**, and takes the rest from the style it is based on. A style
based on none leaves them to whatever it is laid over, and at last to the text's Body.

**Its script levels stand inside its base's**, so a style based on a superscript style that states
a subscript of its own is a subscript inside a superscript.

**A style is a value until a sheet holds it**, and set answers the sheet's own:

    const TextStyle* note = sheet.set(TextStyle{
        .name = L"Note",
        .base = sheet.find(TextStyles::SubBody),
        .ink = InkWell::spotInk(),
    });

## TextStyles

**The names of the framework's styles**: Body, Title, SubTitle, Heading, SubHeading, Section,
SubSection, SubBody and Code. The framework's sheet holds them, and every sheet reaches them where
it does not restate one:

    caption << StyledText{ TextStyles::Title, name };

**Body draws the face, size, weight and slant a run and its format leave unstated** - the Body the
text's sheet finds, which is the framework's where no sheet restates it. An ink they leave
unstated is the text ink.

## StyleSheet

**Named styles over a parent sheet, and the styles texts cache by their values.** find answers the
sheet's own style of a name, else its parent's, up to the framework's sheet, which holds TextStyles
and is over none:

    StyleSheet projectStyles{ &StyleSheet::application() };
    projectStyles.set(TextStyle{
        .name = L"Note",
        .base = projectStyles.find(TextStyles::SubBody),
        .ink = InkWell::spotInk(),
    });
    Text caption{ projectStyles, StyledText{ L"Note", L"Read this first" } };

**The application's sheet is the one AppParams::styleSheet states**, or the framework's where it
states none. A text built with no sheet given is over it.

`namedStyles()` lists this sheet's named styles in display order. `storedStyleCount()` also
counts unnamed and removed styles. `ownsStyle(style)` checks whether the sheet stores the style.
`isStyleListedInChain(style)` checks whether this sheet or a parent lists the style.

**Each style keeps its address for the life of the sheet.** The sheet must outlive any text
that uses it or its styles. A copy of a sheet has its own styles in the same order.
`StyleSheet` disables assignment. Use `replaceNamedStylesFrom` to reload a sheet in place.

**A text over the sheet can outlive the controls that showed it**: the text engine keeps a copy of
every text it lays out, and a tooltip fading out paints the words it was given. A sheet that would
go while the program runs is kept until the windows that drew its texts are gone.

**A name the sheet holds is the sheet's style.** A style named as one up the parents stands in for
it: everything found through the sheet takes it, and so does every base in the sheet - `Name=Code`
with an ink is Code in that ink, for every style based on Code.

**A base is one the sheet lists or one up its parents.** A base leading back to the style is
refused, and so is one reaching, through another style, the style it stands in for.

**A text keeps its runs' styles in a sheet of its own.** See Text styles, StyleSheet cache and
StyleSheet setSilently.

**An edit redraws.** It moves StyleSheet::revision on and raises StylesEditedEvent, and every
window lays out again:

- a change to a style the sheet holds - its fields, its base
- a rename or a removal, since a format naming the style finds another from then on
- a style added under a name one up the parents holds, where it draws otherwise than that one

A style added under a name nothing holds is no edit: no text is set in it yet.

**A field one style lends a run set in another is copied into the run** - see TextLayer - and an
edit of the lending style does not reach that copy.

**A name the text reaches no style of**, written in code or read from a file, sets the words in no
style and raises UnknownStyleEvent - see StyledText. The application logs each such name once.

## StyleSheet cache

The cache stores unnamed styles by value. It ignores the supplied name and returns the position
of the matching entry. Use `storedStyleAt` to read the style at that position.
Cached styles stay off the list of named styles. Adding one leaves the revision unchanged.

**Positions can change when the sheet is reordered.** Look up the position again after
`replaceNamedStylesFrom` or `moveTo`.

## StyleSheet setSilently

Use this when building a temporary sheet or copying styles into a text's own sheet. It applies
the same checks as `set` without changing the revision or sending `StylesEditedEvent`.

## StyleSheet replaceNamedStylesFrom

**Matching names keep their addresses in the destination.** The destination copies the named
styles in source order and resolves each base by name. It removes names absent from the source
and keeps its unnamed styles. The source stays unchanged.

## StyleSheet ReadingScope

**The sheet a text read from a file is built over, while the scope lives:**

    {
        const StyleSheet::ReadingScope scope{ &projectStyles };
        caption = node.get();
    }

A name the file states is found among the text's own styles first, then in the reading sheet and up
its parents. Where no scope is set, the reading sheet is the application's. A scope of none reads
over the application's sheet as well. Scopes nest, and each puts back the one it found. A scope is
held per thread.

**A Text is read when it is taken out of its node**, by get or getTo, so the scope has to stand
around that call and not only around the file's load.

## StyleSheet set

**States a style under its name.** The sheet's style of that name takes the fields and the base,
and keeps its address; a name the sheet does not list adds a style. The strings are copied in.

**A style named as one up the parents and based on none is based on that one**, which is what a
file reads such an entry as. Nothing is answered where the name is empty or the base is refused.

## StyleSheet remove

**A removed style leaves the list and stays where it stands**, so a text based on it draws as it
did, and the sheet holds it until it goes. The styles based on it are based on its base instead,
and one named as a style up the parents that is left based on none is based on that one.

**A file written afterwards names it nowhere**, and a text based on it is written with its fields,
as it is put in another - see Text styles.

## TextEngine layoutGeneration

**What a layout held outside the engine's cache checks** to learn that a build made before it would
come out differently now. invalidateLayouts drops the cache and moves it on - for the font table
above all - and so does an edit to any style sheet. An owner reading a number other than the one it
built at invalidates its own layout.

## ParagraphLook

**A paragraph can set its alignment, indent, line spacing and space before and after.**
Omitted fields come from the TextFormat. The default is left aligned, single spaced, with zero
indent and zero space before and after.

TextAlign, TextIndent, TextLineSpacing, TextSpaceBefore and TextSpaceAfter apply to the current
paragraph and to subsequent paragraphs until another tag changes the field.

    caption << TextAlign::Center << title << k_endLine
        << TextAlign::Left << body;

The space after one visible paragraph adds to the space before the next, in design units.
The gap adds no characters to a selection. Folding a paragraph also hides its spacing.

A tag written in the middle of a paragraph states it for the whole of that paragraph, and a field
written there before gives way to it. Going back to the format's value is stating the value -
`TextAlign::Left`, `TextIndent{ 0.0f }`.

**A text written into another is written as its words and tags would be**: its first paragraph
joins the one the text has reached, and each of its paragraphs takes what it states over the look
in effect where it lands. A paragraph of it that states nothing takes that look whole.

**It belongs to the whole paragraph** - see Edits.

## InlineObject

**A thing standing in a text as one character**: an icon, a space, a vertical space, a flex space
or a tab stop. Its character is k_objectChar, and it is a run of its own.

## TextLayer

**What a wrapper lays over its words**: a style name, the fields it states, a link target, an
anchor name. Each wrapper fills one of them - see ScopedText.

**The inner wins.** A wrapper laid over words fills only the fields they leave unstated, by
themselves or through their base. So the family in
`FamilyText{ L"Georgia", StyledText{ TextStyles::Section, ... } }` is Section's own; the face goes
inside the style, or into a style of the application's own based on Section.

**Two named styles, one inside the other**: the inner is the run's base, and what the outer states
beyond it is copied in as the run's own fields.

**Scripts compound.** A level moves the baseline by its share of the size it is entered at - the
size the words take without it - and takes a share of that size for them.

**A field is drawn from the first that states it**: the run's style and its bases, then the
TextFormat's style and its bases. A face, size, weight or slant neither states comes from the
text's Body, and an ink from the text ink. A link's ink stands between the run's and the format's -
see Links.

## ScopedText

**Words a wrapper lays a style, a link or an anchor over.** StyledText, ColoredText, BoldText,
ItalicText, SizedText, FamilyText, SuperscriptText, SubscriptText, LinkText and AnchorText are each
one, and a text is written through them:

    caption << StyledText{ TextStyles::Title, name } << L" saved "
        << ColoredText{ InkGrade::Muted, when };

**What a wrapper holds is written first, and the wrapper is laid over it** - words, numbers,
objects, other wrappers, a Text built over several statements. Where two state one field, the inner
wins - see TextLayer.

**A wrapper that holds no character writes nothing.**

**A named value is held by reference and a temporary by value**, so a wrapper kept in a variable
must not outlive the named values it was given.

**A number with a format goes through std::format**:
`ColoredText{ InkGrade::Muted, std::format(L"{:.2f}", value) }`.

## StyledText

**Words set in the style of a name**, found in the text they are written into as the wrapper is
written: among its own styles, then in its sheet and up that sheet's parents.

    caption << StyledText{ L"Note", name };

**A name found nowhere sets the words in no style** and raises UnknownStyleEvent, which the
application logs once per name.

## TextPiece

**A run as a document holds it**: its words, its style - named none, its own fields over a base -
its link and its anchor, or the object it is. A piece holding no words states the whole look of the
paragraph it stands at the start of, and of every paragraph after it up to the next such piece -
one stating nothing ends the look in effect.

**Text::pieces and the Text it constructs from them are each other's inverse**, given with the
text's own styles, and a document reads and writes a Text through them - see Dom. A piece may be
based on one of the text's own styles, so pieces hold while the text stands. A base the text
building from them does not reach is found by its name - see Text styles.

## TextRunView

**One run as Text::forEachRun hands it over**: where it stands, its style, its link, its anchor
and its object. The views are into the text and hold while it stands unchanged.

## Edits

`formatRange(range, layer)` changes the style of the existing runs. The layer’s named style
replaces their base and its fields take precedence. Characters, links, anchors, inline objects and
paragraph settings stay in place. An empty range or an unchanged style returns false.

A TextBox subclass calls `formatSelection(layer, stepName)` to record the change as one undo step.
At a caret it changes the typing style. Apply the same layer to a copy for a selection preview,
or use `formattedLayer(typingStyle(), layer)` for a sample at the caret.

**Words put in take on the style where they go.** replaceText lays what goes in under that style
the way a wrapper is laid over its words: what the words state stands, and the surroundings fill
the rest.

- Replacing a range: the style, link and anchor of the first character replaced.
- At a caret: the style and anchor of the character before it.
- At a paragraph's start: the style and anchor of the character after it.
- A link at a caret only from inside it, where the characters on both sides carry it.
- After a line end put in: the style and anchor of the character after the edit, as at a
  paragraph's start - so words put in at once come out as they would typed one by one.

**A paragraph keeps its look through every edit made inside it.** One joined to it takes that look:
every paragraph starting inside what an edit takes out goes, and its words read the look of the
paragraph the edit starts in. The first line of a text put in joins that paragraph the same way.

**A paragraph an edit empties takes the first look of the text put in**, over its own: a text pasted
into an empty paragraph, or over every word of one, starts in the look it was copied in. An undo
puts the paragraph's own look back.

**A line end put in splits a paragraph, and both halves keep its look.** A text put in with
paragraph looks of its own lays each over that look.

**selectedText takes the runs of the range and the looks of the paragraphs starting in it**, its
start and its end included, so a copy of whole paragraphs reads as they look.

**restorableText takes the same, less a look for a paragraph starting at its start**, and
restoreText puts such a text back as it was, every run in the style and every paragraph in the look
it had. An undo
goes this way, so what an edit took out comes back exactly.

## BaseFont

**The format's style over the text's Body**, resolved once per bake. A text holding nothing is drawn
in it and its caret is measured in it, and a layout takes from it whatever a paragraph's spans
leave unstated.

## TextFormat

**TextFormat supplies defaults for character and paragraph formatting.** It can set the style
name, ink, alignment, indent, line spacing and space before and after paragraphs.

**The name is found where the text's are**, among its own styles and in its sheet, each time the
text is laid out. A name found nowhere is reported as a wrapper's is - see StyledText.

**The text's own styles stand over it.** A field a run states, by itself or through its base, wins,
and the format fills the rest - see TextLayer. A paragraph's own look stands over the format's the
same way.

**It is presentation, kept apart from the text.** selectedText, the history and a document never
see it. A copy puts the format of the box it was copied from beside the text, for a preview to draw
it in - see ClaFiTextFormat. A control with a format and no text is blank.

**A layout keeps a copy**, so the caller's format may change or go. An empty format and none are
the same answer.

## TextFormat operator<<

**Each value replaces what the format states of its kind**, and another format replaces every
field it states. Two formats saying the same thing are equal and share a cache entry.

**A size or a family comes in a style.** An application states one in its sheet and the format
names it:

    sheet.set(TextStyle{
        .name = L"Readout",
        .base = sheet.find(TextStyles::Body),
        .fontSize = 11.0f,
    });
    TextFormat{ L"Readout" };

**Values only.** A character, a link or an anchor is refused at compile time.

## TextEdit

**It is all TextLayout::applyTextEdit needs** to tell which paragraphs moved and how far, so it
carries no text.

`delta()` subtracts the replaced length from the inserted length as a signed count.

## EditSelection

**The selection part of EditProps** - the range, caretOnLeft and affinityTrailing. targetX stays
out: it belongs to a run of vertical keys, and an undo does not restore it.

## EditKind

**A run is one step to take back.** Typing, or presses of one delete key, join the open run of
their kind. A run ends where white space and a word meet.

Restore puts saved text back with its own formatting, links and paragraph settings.
The replacement is a single step. A text box uses it when Escape cancels an edit.

## TextHistory

A text replacement stores the removed and inserted text and the selection before the edit.
Use `replaceText()` to replace a range, `applyFormatting()` to change its formatting and
`recordSelectionChange()` to record a selection or typing style change.

`replaceText()`, `undo()` and `redo()` check the length of the plain text. If it differs
from the recorded length, the history is cleared. This check misses changes that preserve
the length.

Pass `after` to `replaceText()` to set the selection that redo restores. This prevents
a typing or deletion step from merging with adjacent steps. Call `endEditRun()` to keep
subsequent edits out of the current step without changing the text.

`lastUndoRedoReplacedText()` reports whether any step in the last undo or redo
inserted, deleted or replaced text. Changes to formatting or the selection alone
leave it false. `TextBox` uses this result to decide when to clear its jump history.

### Step names

The undo and redo lists display the `stepName` supplied to `TextHistory::replaceText`.
If the name is empty, the history uses Type or Delete followed by the inserted or
removed text in the accent ink. Formatting and typing style changes have their own
default names.

The quote combines the lines with spaces. The step menu shows it on one line and fades
text at the right edge when it runs out of room. For a step of blanks alone, the name
gives the count and kind, such as 4 spaces or 2 tabs.

## ColorOverlay

**Color only, asked at draw time.** The shaping never sees the overlay, so a layout takes a new
one without shaping again - a repaint is the cost. A weight or a face would change the shaping, so
an overlay cannot state one.

**Only drawn paragraphs are asked**, so a document taller than its viewport pays for what is on
screen. CodeView is the overlay the framework ships.

## Searcher

**Keep the searcher alive while a SearchResult uses it.** Several pages can share a searcher.
Each result tracks its own match count and current match.

**Choose how to interpret the query.** Both modes fold case in the user's locale.

- SearchMode::AnyWord splits the query at whitespace. Each term can match inside a longer word.
- SearchMode::Phrase matches the full query, including whitespace.

**Invalidate the controls that display matches when setQuery returns true.** SearchResult checks
revision on its next access. Changing the case or order of terms in AnyWord mode can change the
text returned by query() without changing the revision.

**Use a searcher on one thread.** The const method findMatches reuses a buffer to fold the text.
It fills the output vector in text order and merges overlapping ranges.

**Painting searches one paragraph at a time.** The innermost result supplies the searcher.
Matches use the FoundText band. A tooltip has its own window and does not inherit the search.

## Links

`firstOwnedLink()` copies the first target and its range. The result remains usable after
the source text changes. `firstLinkSpan()` borrows the target.

A link is the words of a LinkText. The target is whatever it names - a URL, a path, or a word
the application answers. A document and the clipboard carry any target whole.

**Typing at a link's end goes outside it**, where any other run takes it in. Typing over the last
word of a link replaces part of it, and the new word belongs to the link.

**Two links that meet and name one target are one** - pointed at and underlined whole, and typing
where they meet goes inside.

**A link is drawn in the accent ink** where no color is written inside it, by itself or through
its style. A color around the link gives way to that ink, and one inside it wins.

**A link inside another is the inner's.**

**The underline shows on hover.** The control holding the layout names the hovered link with
TextLayout::setHoveredLink, and the layout underlines it:

- one segment per line, under the glyphs that line shows, in the color of its first glyph
- over the glyphs and any selection band
- with a gap wherever it would cross ink
- unfaded on a line the box cuts

**TextLayout::linkAt** names the link under a point. Past the end of a line, between lines and
below the text there is none.

## Anchors

An anchor is the words of an AnchorText, named by it. It draws nothing. A link reaches it with #
and the name:

    text << AnchorText{ L"clue-17", L"Clue 17" };
    text << LinkText{ L"#clue-17", L"Clue 17" };

**A TextBox following the link selects the anchor's text** - see TextBox::goToAnchor. Of two
anchors with one name, the first in text order is reached.

**Edits treat it as a run**: an edit inside moves its end, deleting all of it removes it, an undo
puts it back, and text typed at its end joins it.

**An anchor inside another is the inner's**, so the outer is reached at the first stretch of its
words the inner does not hold.

## FontRequest

**The size includes the layout scale.** The family can be a generic name. Native layout and
fixed-width cells use the same platform font lookup.

## INativeMonoFont

**The platform's part of a monospace font.** Which characters have a cell, the columns, the tab
stops, the colors, the bands and the fade are MonoFont's, written once for both platforms.

**The cell is the space's advance**, the number the tab stops are measured from. glyphOf answers
a glyph only when its advance equals the cell exactly - on DirectWrite in the face's design units,
on FreeType as the same scaled float from the same design advance.

**A proportional face is asked once.** createNativeMonoFont answers null for it, the core keeps
that as a negative entry, and its paragraphs go straight to the native layout.

## MonoFont

**A character is one column.** A tab moves to the next multiple of k_tabStopSpaces columns, at
least one column on, as the native layouts place their stops.

**extent answers two widths.** `inkWidth` leaves out trailing spaces and tabs, and judges a line's
fit and fade. `width` keeps them, and is what the paragraph measures.

**glyphOf refuses what a cmap lookup alone cannot lay out**, whatever the face holds: control and
format characters, combining marks, the right-to-left blocks, the scripts that reorder or stack,
surrogates and everything past the basic plane. A refusal costs the paragraph its cells and
nothing more, so the list errs toward refusing.

## TextLayout isRangeFullyVisible

Use `isRangeFullyVisible(range)` to check a match before suppressing an overflow tooltip.
Positions refer to the plain text. A glyph outside the box, in a hidden paragraph, in the
edge fade or joined from a later line makes the result false. Other lines can be trimmed.
Empty ranges, ranges outside the text and ranges containing only line breaks return false.

## TextLayout rangeRects

`rangeRects(range)` returns visible rectangles relative to the layout origin. The range uses
positions in the plain text. Wrapping and separated runs can give several rectangles on one
or more lines. Hidden paragraphs and clipped portions contribute no area. `linkRects()`
uses the same placement for all links.

## TextRangeGeometry

Set `range` before passing the object's address to `TextLayout::draw` or `TextEngine::drawText`.
The call replaces `rects` with the rectangles translated by the drawing origin. They remain
available after the layout is reused.

## TextLayout setHiddenParagraphs

Pass sorted, non-overlapping ranges of zero-based paragraph indices. The first paragraph
stays visible. Pass an empty list to show all paragraphs. The caller updates the ranges
when an edit changes their indices.

Hidden paragraphs take no vertical space and are skipped by point hit tests. Their text
positions and line numbers stay the same. A caret rectangle for a hidden position is returned
at the end of the preceding visible paragraph.

## TextLayout paragraphIndexAtY

**Pass the vertical distance from the layout origin.** The result is a zero-based paragraph
index in the document. Hidden paragraphs keep their indices and take no space. Every wrapped
row of a paragraph gives the same index.

A coordinate above or below the layout selects the first or last visible paragraph. An empty
layout returns zero. The lookup uses paragraph bounds and skips the glyph hit test.

## Mono paragraph

**A paragraph on cells is one row of columns**, shaped in one pass over its characters with no
native layout. A paragraph goes on cells when:

- one monospace font covers its whole range, with no change of family, size, weight or style
- it is plain text, with no inline object and no script
- its alignment is Left, Center or Right
- every character has a cell in that font, or CellFallback is MissingGlyph
- where the layout wraps, its ink fits the width the lines break at

Otherwise it is shaped natively. The choice is per paragraph, so one line of Arabic in a source
file costs that line alone.

**The pixels match the native layout's**, ligatures apart: a glyph per character applies none.
Consolas and DejaVu Sans Mono have none; Cascadia Code does.

**CellFallback decides a character without a cell** - set on a layout, or with
WithTextLayout::setCellFallback.

- `Native`, the default, shapes the paragraph natively, where another font can draw the character.
- `MissingGlyph` keeps it on cells and draws the font's missing glyph, so any text costs one pass
  over its characters - the answer for bytes that are not text.

## Paragraph placement

**Lines are placed across a width** - the box, a stated break width, or the block a
HorizontalTextAnchor moves. Placing shapes nothing. Only a justified paragraph of several lines
tells its native layout the new width, through setMaxWidth.
