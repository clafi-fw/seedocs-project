# Controls

What a declaration's one line has no room for.

## ReadOnly

A read-only box still takes the focus, shows a caret, selects and copies. A disabled box answers
none of that, and its text cannot be copied out.

## DropdownEvent

**The handler owns the popup** - what it holds and when it closes. A SplitButton given a
dropdownAction runs that action instead, and raises no event.

## SplitButton

- **Given a dropdownAction**, the strip runs that command, and OnDropdown is not raised. The strip
  stays available whether or not the face's command can run.
- **Given none**, the strip raises OnDropdown and grays with the face, so a list about a command
  that cannot run - the steps behind an empty Undo - is never offered.

## ComboBox

Use `ButtonLayout` for the face and `DropdownItemLayout` for the dropdown items.
Both default to `ButtonLayout::TextOnly`.

Calling `setDropdownItemLayout(DropdownItemLayout{ ButtonLayout::IconLeft })` puts an icon
beside each caption, including in an open dropdown. The face and selection stay unchanged.
Set the layout on the combo box. It applies to all rows.

`DropdownItemIconSize` sets the size of the icons in the list. `DropdownLaneSize` sets
the number of items per column. Use `LaneSizing::UpTo` for an upper limit.

**A pick never changes the size.** The face is as wide as the widest text it would show for any
item, so nothing beside the combo box moves. A window sized once - the application menu - would
otherwise cut a face that grew.

**The list is sized by its items**, as a Menu is. A list wider than the screen is cut to the work
area. Its window then grows by the horizontal bar, so ten rows still show ten rows. A side too short
for the list cuts the window as well, and the vertical bar comes up - see ScrollBars::Auto.

**The initial selection is optional.** Pass `SelectedItemIndex{ 0 }` to select the first item.
Without a selection, `selectedItemIndex()` returns `std::nullopt` and `selectedItem()` returns
`nullptr`. These results also apply while the index lies outside a shared list.
Call `setSelectedItemIndex(index)` with a zero-based index.

**An editable combo box always shows its dropdown strip.** The strip's `shown()`
stays true even if you call `hide()` on it. Press the face to edit the value or the
strip to open the list. An empty list shows “No items”. The face shows the same
message unless you supply `PlaceholderText`. The placeholder is never a selectable item.

**The editor matches plain text.** `textWithoutInlineObjects(text)` removes inline object
markers. `itemInputText(item)` uses the item's text, falling back to its placeholder when
removing the markers leaves no characters.

## ComboBox SelectionChangeEvent

**The selected item index changed.** In an `onSelectionChange` handler, read the selection with
`event.comboBox().selectedItemIndex()` or `event.comboBox().selectedItem()`. Setting the same
index again or previewing an item leaves the selection unchanged.

Choosing a dropdown item raises `onPick` even when the item was already selected. If the choice
changes the selection, `ComboBox::SelectionChangeEvent` comes before `ComboBoxPickEvent`.

## ComboBox ItemPreviewEvent

**Use `onItemPreview` to show the effect of a dropdown choice.** `event.item()` is the text item,
`event.itemIndex()` is its zero-based index and `event.comboBox()` is the box. Moving the
pointer or the current row can trigger a preview without changing the selection.

Opening the dropdown can also trigger a preview of the initially selected row after the delay.
When the dropdown closes, the box previews the selected item again if the last preview
showed a different item. With no selection there is no item to restore.

## EditableDropdown

**Set the initial text through `inputField()`.** Its `TextEditEvent` reports changes made by
typing and by choosing a value. The field stays on screen when the popup closes.

- F4, Alt+Down and the arrow button open the choices.
- A single choice replaces the text and closes the popup. An empty `TextItem` with placeholder
  text offers a way to clear the field.
- With `multiValueFormat` set, each checkbox updates the text and keeps the popup open.
- In read-only mode the user can inspect the choices and copy the text.

Set `EditableDropdownOptions::fieldTooltip` for the text field's tooltip and `maxMenuSize`
to limit the size of the popup. Set `valuesEqual` to compare values using the application's
rules. The default compares strings exactly.

## DropdownMultiValueFormat

**Supply both functions in `EditableDropdownOptions::multiValueFormat`.** The popup calls
`parse` on the current text when it opens. Values outside the supplied items appear as
additional choices. Each change calls `format` with the remaining values in order and any
new choice at the end. Return one line of text.

## ComboBox measureText

The face measures the text it would show for every item, and its current text, and answers the
widest. The current text counts because a derived control may word the face unlike any item -
WhatsClip's pickers write "(Auto)" after the name they found.

## ComboBoxAcceptTextEvent

Raised for a text typed over an editable face, unless it is the value the editor opened on.

- **A handler that takes the text** stops the event - the Themes app reads `+0.02` as a rule.
- **A handler that refuses it** calls `accept.refuse`, and the editor stays up with the reason.
- **Otherwise** the item named by the whole text is picked, ignoring case, or else the first name
  starting with it. A text that finds none is refused.
- **An empty text** picks the item that stands for no value, where there is one - see
  PlaceholderText.

The editor opens on the item's text as AdjustItemTextEvent words it, in plain text.

## DropdownMaxSize

By default the list grows until its placement's room stops it, and a scroll bar comes up for the
rest.

## PlaceholderText

An item with empty text displays its placeholder in the combo box and in the dropdown.
The editor opens with an empty value. Typing the start of the placeholder still finds
the item. Read the placeholder with `TextItem::placeholderText()`.

## TextBox placeholderText

The caret sits over the placeholder while the box is empty. The box includes the placeholder
when measuring its text. Call `setPlaceholderText` to replace it.

## DialogAnswerEvent

The dialog raises `onAnswer` before it closes. `answer` identifies the selected answer and
`button` is the button the user clicked. Use `button` as the owner of a second dialog to
open it above the first.

`shouldCloseDialog()` returns true until a handler calls `keepOpen()`. For example, if
the user chooses Save and then cancels the file picker, call `keepOpen()` to let them
choose another answer.

## Menu

**Build it on the stack**, fill it, then run it - execute returns once the menu has closed. An empty
menu stays closed, unless setPlaceholderText gave it a placeholder to show.

Call `markCurrent(line)` before running the menu to mark the selected choice and open on
that line. Use `openOn(control)` for an item that already supplies its own selection state.
Both scroll the item into view.

**The default highlights the selected row's surface.** Pass `MenuSelection::FocusedIndicator`
to `markCurrent` to keep the indicator visible and give the row focus when the menu opens.
The row stops the state event after marking itself selected.

**The menu measures its columns across visible items.** Standard rows share indicator, icon, and
caption columns. The indicator column takes space when a row shows a checkbox or radio indicator.
Shortcuts align to the right edge of the trailing column, which also holds end icons. Captions
stay within their column on rows without shortcuts too. A page stands its lines in columns beside
one another with addColumn - see Menu addColumn.

Call `hasCommandBarAction(action)` to check whether the command bar already contains
the action.

**The menu is the focus scope for its items.** Home and End go to the first and last
focusable items. Page Up and Page Down move through the list.

## Menu addSubmenu

**Use a submenu for a command with child commands.** `addActions` creates a `SubmenuOpener`
for each action that has items. Call `addSubmenu(action)` to add one directly. To supply
custom content, pass a `MenuContentBuilder` to `addSubmenu` and give the item its caption
and icon as you would with `add`.

Click the item, press Right or rest the pointer on it to open the submenu. The item stays
highlighted while its submenu is open. Escape closes the submenu. Left closes it when
focus cannot move farther left. Resting the pointer on another item closes the previous
submenu. Running a command closes the submenu and its parent menus.

## Menu addControl

**A control of the caller's own stands in the menu as a line does**: under a separator waiting for
it, and closing the list up beside another line when the pointer rests on it. Its click is its
own. One that runs a command closes the menu with closeOnCommand, as a line's click does.

## Menu addColumn

**Call `addColumn` once for each column.** The builder receives the menu. Calls to `add`,
`addSubmenu` and `addControl` inside the builder place items in that column. The columns
share one row. A pending separator appears above that row.

Each column is as wide as its widest item. All columns use the same widths for indicators,
icons and captions. The tallest column determines the height of the row.

## Menu invalidateItemStates

**Call `invalidateItemStates` after a selection changes while the menu stays open.**
The menu refreshes the states of its items, including those inside columns. Both the
previous and the new selection redraw.

## Menu closeOnCommand

**The menu closes, and every menu it stands beside closes after it**, as when a command runs from a
line. The click stops there.

## MenuContentBuilder

**The builder receives the menu to fill.** `addColumn` calls it immediately for the new
column. `addSubmenu` calls it each time the submenu opens. The submenu and its controls
are destroyed when it closes.

## SubmenuOpener

**Activating the item opens its submenu.** An item created from an action builds the
submenu from the action's child commands without invoking the parent action. An item
created with a `MenuContentBuilder` calls the builder to fill the submenu.

## HistoryButton

The arrow opens a `StepsMenu` for the same edit history as the main button. Selecting a
step undoes or redoes that step and all the steps above it. The arrow is disabled when
the main button is disabled.

## TextSelection

`box.selectionEndpoints()` returns a `TextSelection` with the bounded `range` and `caret`.
Use `anchor()` for the opposite end and `caretAtStart()` for the direction. A placed caret
with no selection is at the start of its range. Before placement the caret and the
empty range both start at zero. Select-all ends at the current text length.

## TextBox

**A switchable box starts an edit on entry.** By default, Return, focus loss and
`setEditMode(EditMode::No)` submit it. Connect onAcceptEdit to write the changed value.
Escape restores the original text, formatting and links in one undo step.

Call setSavedText when refreshing a field from its source. Repeating the original value
preserves a draft awaiting correction. A different value replaces the text and clears
history that refers to the previous text.

**A box with EditModeSwitching::No stays in edit mode.** A host that needs submission
calls beginEdit after filling it and submitEdit when the user confirms. An in-place editor
starts before it inserts the opening keystroke. A PromptDialog submits even unchanged text.

The popup uses textOriginInForm to align the text with the value it covers. A newly
opened form ignores the queued character from the key that opened it.

## TextBox history

**Undo and Redo follow the mode.** In edit mode the box supplies its own IEditHistory.
An empty history or a read-only box disables both actions. Outside edit mode the parent
can answer them. Re-enter the box to undo a cancellation.

A walk of several steps leaves the caret where the last one left it and raises one edit.
A CodeEditor names its commands and includes automatic indents in the step that caused them.

## TextBox acceptPaste

Override acceptPaste to check clipboard text before it replaces the selection. Return false to
leave the text, selection and undo history unchanged. The box calls textPasted only after a paste
it accepts.

## StepsMenu

Call `addStep()` for each step, starting with the next one to undo or redo.
`executeUnder(control)` opens the list below the control and returns the number of
steps selected. It returns zero for an empty list or if the user dismisses the menu.

Moving the pointer or pressing an arrow key highlights the current step and all steps
above it. The footer shows the action and count, such as **Undo 3 steps**. With no
highlighted steps, it shows **Cancel**.

The list scrolls above 400 design units in height. Home and End move to the first
and last steps. Page Up and Page Down move through the list a page at a time.

## AcceptEditEvent

**Call refuse(reason) to keep the draft and explain why.** Call refuse() when the handler
already showed a message. The box displays the reason while its form is visible and
keeps it for its tooltip. A key or mouse press clears it.

Return leaves a refused value open for correction. An in-place editor can also refuse a click
outside. A switchable box lets focus move and keeps the draft for the next entry. Escape
still restores the original value.

The event carries the text and the control that requested submission. Use askedBy as the
owner of a question opened in the handler. It can be a dialog button or the box itself.

## EditResult

- Accepted ends the edit. A read-only box finishes without asking a handler.
- Refused keeps the draft available for another attempt.
- Canceled covers Escape and an unchanged value. Set submitUnchanged to offer it anyway.

## EditFinishedEvent

**An edit ends once.** WithInPlaceEdit sends the result to the surviving control after the
editor closes. A refused Enter leaves the editor open and sends no event yet.

- Accepted means the editor closed with approval.
- Canceled covers Escape, skipping an unchanged value and a deferred request that cannot open.
- Refused means the editor closed despite a refusal.

**Defer removal of the control until the event handler has returned.**

## AllowLineBreaks

**The default is `Yes`.** Set `AllowLineBreaks::No` to keep edits on one logical line.
`WordWrap::Yes` can still display that line across several rows.

**With `AllowLineBreaks::No`, the box rejects the whole paste or replacement** if it
contains a carriage return, line feed or null character. `replaceSelectedText` and
`replaceAllText` return false on refusal. The box displays an error and preserves
the text, selection and undo history.

**The host supplies the initial and saved values.** Use `TextBox::isValidSingleLine(value)`
to check them before assignment. Call `showSingleLineError()` to report a failed check.
Pass a message to explain the restriction for a specific field.

## EnterBehavior

**Enter outside edit mode starts an edit.** This property controls Enter inside edit mode.

- Automatic uses Submit in a switchable box and LineBreak in an always-editable box.
- LineBreak requests a line break. A switchable box still submits when focus leaves.
- Submit offers the value in a switchable box. An always-editable box passes Enter to
  the host, which can submit the value and close the form.

**Shift+Enter requests a line break with any EnterBehavior.** A box with
`AllowLineBreaks::No` skips the insertion. A search box uses Shift+Enter to pick the
highlighted result or, with no highlight, to move to the previous match.

## TextBox setDropList

**Call `box.setDropList(onPick, options)` to supply rows yourself.** The handler receives
a DropListPick with the zero-based `itemIndex`, the key modifiers and the input stamp.
Picking a row leaves the text, selection and undo history unchanged.

**Call `box.showList(items, highlightedIndex, placement, anchor)` to show the rows.** Only
`items` is required. The default is no highlight and BottomLeft placement under the box.
Pass a pointer to a containing control to anchor the list to it. For a list beside a word,
pass a FloatRect in form coordinates as the fourth argument.

**To track placement**, pass a callback as the third argument to `setDropList`. It runs
after each layout pass of the list. Read `isListAboveAnchor()` there to see whether the
popup opened above its anchor or moved there as its size changed. A hidden list returns false.

- Read the highlight with `highlightedListIndex()` and move it with `highlightListItem(index)`.
- `hideList()` closes the popup and keeps the rows. Passing empty items to `showList` clears them.
  Check `isListOpen()` for visibility and `hasListItems()` for content.
- The list handles its keys first. The box passes remaining keys to `onEditModeKeyDown`
  before moving the caret. Escape and loss of focus close the list. By default Tab
  closes the list and moves focus. See DropListOptions.

**A box has one list.** Calling `setDropList` replaces any EditSuggestionProvider.
Call `setDropList({})` to detach the handler. Attaching a provider replaces the handler
and the box ignores calls to `showList` while the provider supplies the rows.
The box keeps the list closed while read-only or outside edit mode.

## EditSuggestionProvider

**Attach the provider with `box.setSuggestionProvider(&provider, options)`.** Keep it alive
while attached. Pass `nullptr` to detach it. A read-only box or a box outside edit mode
keeps the list closed.

**Return EditSuggestions from `suggest(text, request)`.** Both requests carry the current Text.
Fill `items` with the rows to display. Set `highlightedIndex` to highlight an initial choice.
An empty list closes the popup.

- `SuggestionRequest::Typed` asks for matches after an edit.
- `SuggestionRequest::All` asks for all choices. Press F4 or Alt+Down, or call
  `showAllSuggestions()` from a button.

Enter picks the highlighted suggestion. Shift+Enter keeps its usual line break behavior.

**Return the replacement from `replacementText(itemIndex)`.** The index refers to the latest
list. Return `std::nullopt` to leave the text alone. The box applies a replacement in one
undo step and checks it against AllowLineBreaks.

## SuggestionOptions

**The host chooses the popup's position.** The default anchor is the box itself. Set `anchor`
to a containing control to include a button beside the field. Set `placement` for the side
and alignment, and `list` for the DropListOptions.

**The host decides what follows a pick.** Supply `onPick` to act after the box accepts the
replacement. Without a callback the user can continue editing.

- `openOnDown` opens the list with Down when closed. Set `consumeDownWhenEmpty` to claim
  Down even when the provider returns no rows.
- `onlyAtEnd` limits automatic requests to edits that leave a bare caret at the end.
- `afterLayout` waits for the layout to settle and combines pending edits into one request.

**Call `hideList()` to close the list and cancel a pending refresh.** Leaving edit
mode, losing focus or detaching the provider also closes the list.

## InPlaceEditForm

**The window is a menu**: it takes the pointer, never the activation, so the form being edited stays
lit behind it and gets the focus back. The focus is one per application, so the caret works there -
see Input.

A button with `MouseFocus::Keep` can run an edit command on the text box while the editor stays
open. Undo and Redo use the box's history, including the list of steps on a HistoryButton.
A command on the surrounding control ends the edit first. A refused value keeps the editor open
and cancels that command.

## HexPane

**A click puts the caret in the selected pane.** HexPane::HexDigits shows two digits per byte.
HexPane::Ascii shows printable ASCII characters and a dot for each other byte. The arrow keys
move by the same byte offsets in both panes.

## ToolButton

**A press leaves the focus where it is.** A tool button stands beside the work it acts on, so the
focus stays in that work, and the keys still reach the button.

**Tool buttons used as a list's items state MouseFocus::Self**, as TreeItem does: a focus scope
makes current and selects only the items a mouse press focuses.

## LinkButton

**Give the button ordinary text.** The caption uses the theme's link ink and underlines on hover.
The default ClickTarget::Self gives the button its own hover state and click target.

## AppButton

**Select AppMenu and import `ClaFi.Controls.AppButton`.** Browser and DocumentPages include
AppMenu automatically. The button presents appMenuAction. Supply the application's icon through
OnDrawIcon.

## appMenuAction

**Import `ClaFi.Controls.AppButton` from the AppMenu brick.** Each AppButton presents this
action. The window application connects the action to the menu at startup.

## CaretMoveEvent

Raised for an arrow key, a mouse click, an edit, and a focus change. **Ask the box where the caret
is** - TextBox::caretLineColumn.

**Reading the current position can trigger layout.** `TextBox::bindCaretReadout` passes the
formatted line and column to a callback on each caret move. The default,
`InitialCaretReadout::OnFirstMove`, waits for the first move. Pass
`InitialCaretReadout::Immediately` to receive the current position when connecting.

## TextBox SelectionChangeEvent

**The selected range has changed.** A `box.onSelectionChange` handler reads the new range from
`event.sender().selection()` and the selected text from `event.sender().selectedPlainText()`.
Clearing a selection raises the event. Moving a bare caret or swapping the anchor and caret of
the same range leaves the selection unchanged. An edit that changes the selection raises
`TextBox::SelectionChangeEvent` before `TextEditEvent`.

## TextEditEvent

Covers every edit - typed, deleted, pasted, cut, undone or redone. **It is raised last**, so a
listener may do anything with the text or the box. A caret move alone raises CaretMoveEvent.

## LinkClickEvent

**The sender is the control whose displayed text holds the link.** A handler that opens the link
calls stopPropagation(). A browser can handle a relative target against the page that contains
the link. The dispatch method takes the source form and a callback that emits the event.
An unstopped target with a scheme reaches the application's registered handler with the input
stamp. For cells, see CellLinkClickEvent.

**A live link in a TextBox shows an underline and a hand pointer.** Press and release on the
link without selecting text to follow it. Return follows the link at the caret, including either
end of the link. See TextBox::linksRequireCtrl.

- A fragment `#name` in the box's own text is relative to that text. The box resolves it itself.
  See TextBox::goToAnchor.
- Other targets raise the event. A containing browser can resolve a fragment the box cannot find.
- An unstopped target with a scheme reaches the scheme handler. See AppContext openLink.

The click goes no further up.

## TextBox linksRequireCtrl

**By default, an editable box requires Ctrl and a read-only box allows a plain click.** Override
this when a plain click has another use, such as opening an in-place editor over read-only text.
The same rule applies to the pointer, the underline, Return at the caret and the link tooltip.

## GetLinkTooltipEvent

**The tooltip shows the link's target by default.** A handler can set tooltip.text to supply a
body. The event carries the text range and has already set the tooltip to open above the anchor
rectangle supplied by the control. When the hovered link changes, the control calls
Tooltip::hoveredZoneChanged() to refresh the answer.

**A TextBox supplies a tooltip over the hovered line.** In the absence of a handler's body, the
box supplies one of the following:

- For a local anchor, AdjustTooltipEvent::writePreview shows the formatted paragraph in
  a six-line area.
- For any other link, the tooltip shows the target.

When TextBox::linksRequireCtrl returns true, the box appends a muted line to the tooltip,
including a body supplied by a handler. The line reads "Ctrl+click to follow".

## LinkContextPopupEvent

**A handler that shows a menu stops popup.** The event carries the target and its text range.
When the original popup request continues, the control follows its usual menu path.

A TextBox raises this before its edit menu on a right mouse click on a link, or on a keyboard
menu request with the caret in a link. A menu requested from the keyboard drops at the caret.

## TextBox goToAnchor

Lands on the anchor as a browser lands on a fragment, and returns false where the text holds no
anchor of that name.

- Two anchors of one name - the first in the text wins.
- A far jump glides like any scroll the box asks for.
- A link to `#name` in the box's own text calls it.

**Every jump is remembered** for goBack, whether a link or the application made it.

## TextBox goBack

A place is the selection and the line at the top of the view. With nothing to go back or forward
to, Alt+Left and Alt+Right go on to whatever is above the box.

**Edits move the places:**

- an edit made through the box carries every place along, so going back after typing lands where
  the user was;
- an undo or a redo drops the history, as the box is not told what it changed;
- a host writing the text keeps the history, and a place is clamped to the text when it is gone to.

## SearchBox

`startSearch(text)` focuses the field and selects the query. `startSearchFromSelection(source)`
uses the selection in a focused text box. A null or unfocused source, empty text or text
containing CR, LF or NUL leaves the previous query in place.

`setSearchText(text)` leaves focus alone and rejects the same three characters. An empty
value clears the query. Undo restores the previous text after a clear.

**The owner does the searching.** Handle `onSearch` and read `SearchEvent::request`.
Call `setMatchStatus` with the selected match and the total count. Use `showList` for
suggestions or search history.

- `SearchRequest::RunQuery` requests a search when the text changes, including when it
  becomes empty. Down also requests the query again if a hidden list still has items.
- `SearchRequest::NextMatch` and `SearchRequest::PreviousMatch` move through matches.
  With no list item highlighted, Enter requests the next match and Shift+Enter the previous one.
- `SearchRequest::PickListItem` identifies a choice from the list. Read the zero-based
  index in `SearchEvent::itemIndex`.
- `SearchRequest::RestoreFocus` asks the owner to return focus to the searched content.
  Escape hides an open list first. With the list closed, Escape requests focus restoration
  and keeps the query.

The Previous, Next and Clear buttons appear when the query contains text. Previous and Next
are disabled when the match count is zero.

**Ctrl+F, F3 and Shift+F3** are StdActions::find, findNext and findPrevious.
Call `bindFindActions(host, start, canStep, step)` with a host that receives actions from
both the search box and the searched text. Find calls `start()`. The two step actions use
`canStep()` for availability and pass FindTarget::Next or FindTarget::Previous to `step`.
Rebinding replaces both listeners. Destroying the box disconnects them.

A bound box refreshes both step actions on every call to `setMatchStatus`. Two pages can show
the same count while only one of them can step through the current query.

## SearchBox handlePhraseSearch

Pass the active `SearchResult` for `RunQuery`, `NextMatch` and `PreviousMatch`, or
`nullptr` when there is no page. For `RestoreFocus`, the optional last argument specifies
which control to focus. The box uses it only for this request, so the owner can supply the
current page after a tab switch. The owner handles `PickListItem`.

## SearchBox listKeepOpenModifiers

**Hold all configured modifiers to keep the list open after a pick.** For example, set Alt to
let the user open several results in background tabs with Alt+Enter. Each pick still raises
`SearchRequest::PickListItem`.

## SearchBox listDismissal

`DropListDismissal::OnPick` closes the list on `PreviousMatch` or `NextMatch` and before
an ordinary pick. Use `DropListDismissal::ByOwner` to keep results open while the user
types or steps through matches. The owner calls `hideList()` when the user opens a result.

## SearchBox setMatchStatus

Pass a `SearchResult` pointer or a zero-based match index and a count.
Use `nullptr` to clear the status or `std::nullopt` to show a count without a selection.

A selected match shows its one-based position and the total, such as `2 of 7`.
With no selected match, the box shows `? of 7` or `No results`.

Call `setMatchCountSuffix(L"on page")` before `setMatchStatus` to label a count that covers
only part of the search. With no selected match, the box then shows `7 on page` or
`0 on page`. Pass an empty suffix to restore the default labels.

## SearchBox showList

**The caret stays in the box.** Pass DropListItems and an optional zero-based index to showList.
Read the highlighted index with highlightedListIndex and change it with highlightListItem.

- Down highlights the first item. Up on the first item clears the highlight.
- Enter or Shift+Enter on the highlighted item, or a click on any item, raises
  `SearchRequest::PickListItem`. Read `itemIndex`, `modifiers` and `stamp` from SearchEvent.
  The query, selection and undo history stay unchanged.
- With no highlight, Enter raises `NextMatch` and Shift+Enter raises `PreviousMatch`.
- Escape, Tab and loss of focus hide the list.

**Hiding the list keeps its items.** Check `isListOpen()` for visibility and `hasListItems()`
for content. If the hidden list still has items, Down raises `RunQuery` so the owner can
show it again. Passing an empty list to `showList` clears the items and hides the list.

## ScrollBars::Auto

**A bar comes up against a ceiling** - the box's MaxSize, or the window for a root box. A box
inside another takes its vertical bar from the slot it was laid out into.

**A bar takes its strip from the other axis.** Content that fits beside no bar is measured again
beside one that comes up, and may need the second bar too.

## PromptDialog

**Derived prompts can set the availability of OK through `acceptButton()`.** Return in the text
box uses the same availability.

**A handler may refuse the answer** with AcceptEditEvent::refuse, and the dialog stays up with the
reason under the box. **It may ask a question of its own** first, owned by askedBy, so it stacks on
top. Told no there, it refuses with no reason, and the dialog stays as the user left it.

## MessageDialog

The message is read-only. Users can select and copy its text.

Call `addAnswerButton()` for each answer in left-to-right order, then call `execute()`.
The first button has focus by default. To choose another button, call `makeCurrentItem()`
on the button returned by `addAnswerButton()` before calling `execute()`.

## MessageDialog OnLinkClick

The dialog raises the message box's LinkClickEvent again here - the same event object. **A handler
that stops it** keeps the box from handing the target to the scheme registry. Otherwise the link opens
as in any TextBox - see LinkClickEvent.

## MessageBar

A band across the top of what it is about. **The page goes on while it shows** - an answer runs its
handler, and the page hides the band once the question is settled.

The icon sits in its own column, and the message wraps beside it. A link opens when clicked.
Give the bar `ClickTarget::Self` if it sits inside another control that takes clicks. The answers
sit at the right end, each as wide as the widest.

**The bar is a callout to the theme**: it wears the Callout size set and the callout element of
its icon - see calloutElementOf - so its surface, its band down the left edge and its padding are
the theme's.

**An answer names what the page does** - Read as text. It is a Button, and the arguments after the
handler in addAnswer override the band's own - an icon for the caption, or MouseFocus::Keep to
leave the focus where it is.

## EditTarget

**State `textRect` and `textAnchor` as the covered control lays its text out.** The editor takes
the rect's width as its minimum, and the same anchor. Its glyphs then land on the covered ones, and
nothing jumps as it opens. `textRect` is in the coordinates of the form the control is in.

- **The whole rect is a minimum**, height included. The editor hides the old text, so a box that
  shrank to what is typed would let a wrapped caption show from under it.
- **The window grows right and down** from its top left. Text that outgrows the rect moves a
  centered or right-anchored run away from the covered one.
- **`typed` replaces the value**, which opens selected whole. A combo box opened by typing a
  character starts its value with it, and the old value stays in the undo history.
- **`submitUnchanged`** lets the user accept a generated value without typing. In a
  `WithInPlaceEdit` control, return true from `shouldSubmitUnchangedText()` to enable it. Escape still
  cancels the edit.
- **`suggestions` points into the caller's list**, which is safe because the editor runs its loop
  inside the call that opened it - see SuggestionList.

## SuggestionList

**The in-place editor uses the text box's suggestions.** Set `EditTarget::suggestionProvider`
to an EditSuggestionProvider or point `EditTarget::suggestions` at a fixed list of TextItems.
The provider takes precedence. Keep the source alive while the editor is open.

**A fixed list matches the trimmed prefix against `itemInputText(item)`, ignoring case.**
An item with empty text shows its placeholder. Clearing the text hides the fixed list.

- Edits anywhere in the text request matches after layout.
- F4 or Alt+Down requests all choices.
- Down highlights the first item. Up on the first item clears the highlight.
  Page Up and Page Down move a page at a time.
- Enter with no highlight submits the typed value. Escape closes an open list.
  A second Escape cancels the edit.

**The editor submits a pick by default.** Set `EditTarget::submitOnPick` to false to
continue editing. For a grid cell, set `GetCellEditorTextEvent::submitOnPick` to false.
A folder provider can then append a separator and suggest subfolders of the chosen folder.

## WithInPlaceEdit editorSuggestions

The default answers none, and the editor lists nothing - see SuggestionList.

## DropList

`TextBox` uses `DropList` for search results and edit suggestions. `CodeEditor` uses it for completions.

**The target keeps keyboard focus.** It passes keys to `DropList::handleKeyDown`. The list
receives pointer input directly.

`isOpen()` returns true while the popup is visible. Calling `hide()` keeps the items.
Pass an empty list to `show()` to close the popup and clear the items.

## DropList handleKeyDown

**Pass the key to the list before the target handles it.** Return from the target's handler if
the list sets event.handled. A closed list leaves every key to the target. An open list ignores
a key already handled.

- Up and Down move the current row. See UpFromFirst. Set `shouldNavigateWithModifiers`
  to false to leave modified arrow and page keys to the target.
- Page Up and Page Down count the current row and any dividers in the page height. They move
  at least one row when another row is available in that direction.
- Enter picks the current row with the modifiers and input stamp from the key. With no current
  row, the target decides what Enter does. See DropList::pick.
- Escape closes the list and takes the key.
- By default Tab and Shift+Tab close the list and leave the key for focus navigation.
  With `shouldPickOnTab` enabled, Tab picks a highlighted item with the key's modifiers
  and input stamp. With no highlight it still closes the list and leaves the key to the target.

To handle navigation directly, use moveHighlight, moveHighlightByPage and pickHighlightedItem.

## DropList show

**Pass the items and an optional highlighted index.** An empty list clears the items and hides
the popup. BottomLeft aligns the list to the anchor's left edge and BottomRight to its right.
The list is at least as wide as both the anchor and DropListOptions::minWidth.

- A control anchor must be the target or contain it. Otherwise show throws std::logic_error.
  The list follows the anchor as it moves and resizes.
- A rectangle uses coordinates in the target's form and moves with the target. A CodeEditor uses
  this overload to place the list beside the caret.

**Use setPlacementCallback to track placement.** The callback runs after each layout pass.
Read isAboveAnchor to find out which side of the anchor the list occupies.

## DropList pick

**The handler receives a DropListPick.** Its itemIndex is zero-based. With the default
dismissal, the list closes before the handler runs unless the user holds every modifier in
a nonempty keepOpenModifiers. With DropListDismissal::ByOwner, the owner closes the list.

## DropListItem

- A flex space in the text pushes the following text to the right edge.
- The tooltip appears beside the highlighted row, on the left if the right has too little room.
- Set dividerBelow to separate groups of items. A divider takes space within the height limit
  and has no item index.

## DropListOptions

**Set the options when constructing the list.**

- maxVisibleRows limits the height using the measured row height, spacing and dividers.
  Set it to zero to let the available screen space determine the limit.
- UpFromFirst::KeepHighlight leaves the first item highlighted on Up. With no highlight,
  Up starts at the last item.
- UpFromFirst::ClearHighlight clears the highlight on Up from the first item. Another Up
  leaves the highlight empty.
- `shouldPickOnTab` defaults to false. Enable it to let Tab pick a highlighted row.
- `shouldNavigateWithModifiers` defaults to true. Disable it to pass Up, Down, Page Up and
  Page Down to the target when the user holds Shift, Ctrl or Alt.

## HexView SelectionChangeEvent

**Read the selection from event.sender().** Use HexView::selection for the range and anchorOffset
and caretOffset for its direction. An onSelectionChange handler receives a
HexView::SelectionChangeEvent even when the view sets the same endpoints again.

## HexView

**Select HexView in the application build.** List `HexView` in `<target>.bricks.txt` and import
`ClaFi.Controls.HexView`.

**Keep the bytes alive while the view uses them.** Call setBytes with an empty span before
releasing the buffer if the view will outlive it. Each line holds up to sixteen bytes.

**Both endpoints count.** Calling `setSelection(5, 2)` selects four bytes when the view has
at least six. Pass true as the second argument to setCaretOffset to keep the anchor fixed.
Otherwise the anchor follows the caret and the selection covers one byte in a nonempty view.

## FoldingTextBox

**Import ClaFi.Controls.FoldingTextBox and ClaFi.Core.System.UiTypes.** The common library
provides the base class. Pass GutterStyle::Chevrons for fold controls, GutterStyle::Divided
to add a vertical rule, or GutterStyle::None to omit the gutter.

**Override foldBlocks to return the blocks in opening order.** Each FoldBlock names the
opening and closing paragraphs. Both indices start at zero. The opening paragraph stays
visible. Set `keepClosingLine` to keep the closing paragraph visible too. The range returned
by `hiddenLines()` must contain at least one paragraph. Put the outer block first when
two open on the same paragraph. Set `closingTag` to draw text after the
ellipsis. Leave it empty for a heading with no closing text. Call collapseBlocks after
setting the text and blocks to start with the blocks folded.

For editable text, override `layoutTextChanged(const Text&, const TextEdit*) const`.
When the edit pointer is null, rebuild the block list and call `clearCollapsedBlocks()`.
For an incremental edit, call `adjustFoldsForEdit` with the first and last affected
paragraph indices before the edit and the change in paragraph count.

**Hover over the ellipsis to preview the hidden paragraphs.** The preview has room for six
lines. Further lines continue on the last visible line at reduced opacity. Text running
past the right edge fades.
The closing tag shows the same preview. Set `openingTag` to the tag's range within the
opening paragraph. The tag is part of the hover area when it stands immediately before
the ellipsis.

## CodeView

List `CodeView` in `<target>.bricks.txt` and import `ClaFi.Controls.CodeView`.
The build includes Syntax. CodeView starts read-only. It supports navigation, selection,
copying, syntax coloring, IndentGuides and folding.

**Colors are an overlay.** Copying preserves the text's own formatting. The view draws
colors one paragraph at a time.

- `language` is a Syntax::Language by value. Choose one from Syntax::Languages or supply
  your own. Set `detectLanguage` to DetectLanguage::Yes to choose it in OnDetectLanguage.
- `inks` holds one ink per token kind. A kind with the text's own ink needs no overlay.
- The defaults are WordWrap::No and TextFormat{ TextStyles::Code }. Constructor arguments
  can override either.

### Folding

The gutter shows a chevron at the first line of each fold. Click the chevron to
hide the lines through the block's closing line. Text, comments, statements and other
blocks after the closing marker keep that line visible. Whitespace, attached punctuation
and matching parent closers alone allow it to fold. Only blocks with lines to hide get
a chevron.

CodeView reads the displayed text for folding by default. Override `foldingText()` to
return the original text when the box shows marks for control characters. Keep the
character offsets and line breaks identical to those in the displayed text.

The opening line shows an ellipsis followed by the hidden closing text, such as `}`
or `};`, when space permits. Hover anywhere
from the opening bracket through the closing punctuation to preview the hidden text.
Click the chevron again to show the hidden lines. The gutter stays at the left edge
when the source scrolls sideways.

The gutter's context menu offers **Expand all**, **Collapse all**, and **Collapse others**.
**Collapse others** keeps open the blocks containing the line where the menu was raised,
including any block that opens on that line.

The full source is available to search, select, and copy while folded. A caret moved into a
fold opens it. Collapsing a block around the caret moves the caret to the end of the opening
line. A nested fold keeps its state when its enclosing block opens again. An edit that touches
a fold opens it. Replacing the source, including through undo and redo, clears the folds.

## CodeEditor

List `CodeEditor` in `<target>.bricks.txt` and import `ClaFi.Controls.CodeEditor`.
The build includes CodeView and Syntax. CodeEditor derives from CodeView and starts
writable. It adds indentation, comment commands, completion and parameter hints.
A writable editor allows scrolling past the last line. See ScrollMetrics.

**Completion** draws on the Syntax::CompletionEntries set through `completion`, the keywords, and
the names the text declares - see CompletionList. The list is named, not copied, and the host keeps
it alive. A box with no list, or a read-only box, completes nothing. The list also feeds the
signature tooltip - see CodeEditor::showParameterTooltip.

**A title block** - the comment lines a text opens with to state its settings - completes out of the
Syntax::TitleBlock set through `titleBlock`, named the same way.

### Indents

The box sets each line's indent as it is typed, at the column the language places it - see
IndentRule. A read-only box does none of this.

**Enter** puts the new line where the language places it.

- The line left loses its trailing blanks. Where Enter finished its first word - an else, an
  end - that word places the line first.
- The text carried down loses its leading blanks and is placed as a line of its own.
- A closer carried down from under its opener - `begin|end`, `{|}` - keeps an empty line between
  the two, with the caret on it.
- An opener left at the end of the line - begin, try, case, a class with a body, a brace - is
  closed below it while nothing below closes it.

**A finished first word places its line** - end, until, else, except, finally, a visibility word,
a begin under a then, a section word, a closing bracket. The character after it, Enter, or a
completion row taken finishes the word. It happens once, so a line moved by hand stays.

- **Tab** with nothing selected, or a selection inside one line, puts in the blanks to the next
  stop. A selection past a line, or holding a whole line, moves its lines - see
  CodeEditor::indentLines. **Shift+Tab** moves them back a stop.
- **With Ctrl or Alt held, or right after Escape**, Tab moves the focus on - the way out of a box
  that takes Tab. A read-only box never takes Tab.
- **Backspace** in a line's indent, with nothing selected, goes back to the previous stop.
- **Home** goes past the blanks the line opens with, then to the line's start.
- **A paste** of several lines moves as one block. Its first whole line goes where the language
  places it, and the rest keep their shape against it. Where the paste's first line came without
  its indent, the line after it is placed too, and the rest follow that one.
- **Reindent** - StdActions::reindent on the edit menu, or reindentLines - places the lines the
  selection reaches, or every line, top down. A line of blanks is emptied, and a line running on
  inside a comment or a string stays as written.

**Each is one undo step**, after the key's own. The first undo takes back what the box did, the
second what was typed. A step that moves lines lands the selection with them, and so does its
redo - see TextHistory.

**Toggle comment (Ctrl+/)** is available in an editable CodeEditor whose language defines a line comment.
It adds a marker after the indentation of every nonblank selected line, or of the caret line
when there is no selection. If all those lines already start with the marker, it removes one
marker and up to one following space from each. The change is one undo step.

**The unit** of one level is indentUnit, four spaces unless stated - or, with detectIndent on, what
the text says. See DetectIndent.

## CodeEditor indentLines

Tab's move of lines, for a command to call; outdentLines is Shift+Tab's. A line of blanks stays,
and so does a line the selection reaches only at its start. The selection moves with the text.

## CompletionList

**CodeEditor uses the TextBox list.** It anchors the list to the word at the caret.
Use `isListOpen()` to check visibility and `hideList()` to close it and cancel pending requests.

**It opens** on the first character of a name typed and on a typed dot, and narrows with each
character after. Ctrl+Space lists everything the place can take, a name typed or not. Only a typed
character opens it, so a paste does not. It stays closed inside a comment or a string, a title
block's line aside.

**It closes** when nothing matches, when the name is backspaced away, on Escape, and when the caret
leaves - a mouse click, an arrow key, the focus going.

**What it lists:**

- After a dot, the members of the class the dot reads and of its parents - see
  completionMemberClasses. Where that class is unknown the list stays closed, Ctrl+Space included.
- Elsewhere, the text's own names first, nearest scope ahead - the caret's routine, the routines
  around it, the globals - then the host's names and the keywords, each run in name order.
- A name shows only where it is in force. A local and a global of one name both show, the local
  first, and a host name of that spelling after both.
- An exact match leads the list, whichever run it stands in - typing `do` lists the keyword ahead
  of a `Document` the text declares. Several exact matches keep the order their runs give them.

The text's declarations are read as the list opens, and again on Ctrl+Space - see
DeclarationReader. The current row's signature and hint show beside the list - for the text's own
names, the declaration as written.

**Taking a row.** The first row is current as the list opens. Return or Tab takes the current row,
a mouse click any row. Its spelling replaces the name typed in one edit, with the caret after it -
`str` becomes `StrToInt` in a language that ignores case. The character the taking press queued -
Return's line break, Ctrl+Space's space - stays out of the text. Up and Down move one row.
Page Up and Page Down move one view. Holding Shift, Ctrl or Alt leaves these keys to the editor.

**On a title block's line** the rows are the block's alone:

- up to the sign, its keys, less those the block's other lines state;
- past the sign, the values of the line's key, less those the line holds.

There the prefix's mark, the equals sign and a comma open the list too, with nothing typed. A key
taken where nothing follows the caret is written with ` = ` and lists its values at once. A value
is written a blank off the sign or the comma. So `//#Doc` becomes `//#DocTypes = `, and a Return
on Smeta gives `//#DocTypes = Smeta`.

The list is at most ten rows tall and at least 180 design units wide, its left edge at the start of
the name.

## ParameterTooltip

The signature of the call the caret is in, from its opening bracket, with the entry's hint under it.
The argument being written is bold, and a routine with no parameters reads No parameters. **The
caret stays in the box**, and the pointer passes through the tooltip.

It shows only in a box that has a completion list and can be typed into, in a language with a
ParameterReader.

- **It opens** on a typed `(` or `[` after a name that resolves - a routine the host lists, a member
  of the subject before a dot, a routine the text declares. Ctrl+Shift+Space opens it anywhere
  inside a call. A bracket inside a comment or a string opens nothing.
- **The mark follows the caret** across the commas, and past the last parameter nothing is marked.
  A call may span lines.
- **It closes** when the caret leaves the call, when the focus leaves the box, and when the window
  moves or loses the focus. Escape closes it too, after the completion list where both are up.

A name that is no routine shows nothing - a type or a class cast, a property with no index, a
variable. A routine shadowed at the caret by a variable of its name shows nothing too.

It stands above the caret's line, its left edge at the opening bracket. It goes below where there is
no room above, or where the completion list is above the line. It is no wider than a tooltip's line,
and a long signature wraps.

## IndentGuides

Yes by default, over the blocks the language reads - see BlockReader.

A guide runs at the x of the opener line's first character, from the line under the opener to the
line over the closer. It breaks beside a line whose text starts at or left of it - a private, an
except. It is one device pixel wide, in the Faint ink, under the text and its selection band. The
innermost block around the caret's line is drawn in the Subtle ink.

## ScrollRange

The viewportExtent is the visible length along one axis. The contentExtent is the full length
of the content along that axis. Both use scaled pixels for a scroll bar. The maximum position
is the content extent minus the viewport extent, or zero when the content fits.

For example, a 40-pixel viewport over 190 pixels of content gives a maxPosition() of 150.
A Slider uses a viewport extent of zero, so its content extent is its maximum value.

## ScrollMetrics

A ScrollBox reads these settings from its body through Control::scrollMetrics().

**stepSize** gives the distance a button press or a wheel notch moves the view along each axis,
in design units. It also sets the depth of the edge fade. A TextBox uses its last line's height
for the vertical step.

**allowScrollPastEnd** lets the last line scroll to the top of the viewport. A CodeEditor enables
this while editing and disables it in read-only mode.

- The wheel, the bar, a drag and Page Down reach the room below the text. Page Down moves the view
  as far as the caret travels.
- Bringing the caret into view - Ctrl+End, a line typed below the view - stops at the bottom
  margin and never enters the room.
- A resize keeps the last line where it is. Lines deleted at the end shrink the range, and the view
  glides back to the new end.
- The bottom fade ends with the text, so a last line near the bottom edge is not faded.
- Under ScrollBars::Auto the room counts as content, so a box inside another shows its bar for any
  text of two lines or more. A root box leaves the room out, so a text that fits it does not
  scroll.

## Control scrollMetrics

**The ScrollBox asks once a pass**, right after the body is measured. Answer from what that pass
left - a TextBox reads its last line's height off that layout. The default returns ScrollMetrics{}:
a step of 20 on both axes, and no scrolling past the end.

## ScrollBox bodyExtent

**The room past the end is part of the body.** The body is laid out into its slot plus the travel
that brings the last step to the top.

- The body's surface paints the room, and a mouse press there reaches the body - a text box puts
  the caret on its last line.
- A drag selection autoscrolls into the room, and the bar's range takes it in.

**Only a box whose height is dictated** - Fill, or hosted as a body - lays the room out. A box
growing to hold its body would grow by the room instead. A body that wraps takes no room, nor does
a body aligned other than Fill.

## DetectIndent

Yes by default. A text handed over whole is read for its unit, and one that says nothing keeps
indentUnit. **setIndentUnit ends detection**, so a unit picked by hand stays. Switching detection
back on reads the current text at once.

## DetectLanguage

**The box raises DetectLanguageEvent** for each text handed to it whole, never for an edit.
Switching to Yes asks at once, for the text the box holds.

**setLanguage ends detection**, so the next text does not override a language picked by hand.

The answer decides what the box draws in, and the language property keeps the stated language. A
handler that answers nothing leaves the text plain.

## DetectLanguageEvent

The sender is a const CodeView, including when a CodeEditor raises the event.

**The box asks lazily**, when its layout takes the text - at the next measurement or paint, not
when the text was set. A handler reads what it needs from the event and from state it holds itself.

The pass that asked draws the answer. A handler that changes anything else invalidates it all the
same. A box switched to detection by hand asks from outside a pass, and there only the invalidate
brings the change to the window.

## PictureView SelectionChangeEvent

**Read the pixel from `event.sender().selection()`.** The coordinates are zero-based. Use
`selectedColor()` for the color. Both return `std::nullopt` when the selection is empty.

An `onSelectionChange` handler runs when the selected pixel changes or the selection clears.
`setPicture` also raises the event, even if the new picture has the same dimensions and the
crosshair stays at the same coordinates. A new picture opens on its middle pixel.

## PictureView PixelActivateEvent

**A double click on a pixel raises `onPixelActivate`.** A double click outside the picture
leaves the selection alone. WhatsClip opens the color editor for the selected pixel.

## PictureView ZoomChangeEvent

**The zoom factor changed.** Read it with `event.sender().zoom()`. The view fits a new picture
once it knows its size during layout. If that changes the zoom, `onZoomChange` runs then.

## PictureView

**The view borrows the picture** - whoever gave it keeps it alive while it is shown.

**Zoom is in device pixels**, so 1 draws the picture one for one at any form scale. A new picture
opens in the middle, at the zoom that shows all of it, never above one for one.

**One zoom step multiplies the zoom by `k_zoomStep`.** Pass fractional steps to `zoomBySteps`
for smooth wheel input. Use zero and `maxZoomSliderPosition()` as the slider limits. The upper
limit can be fractional. Convert a position with `zoomFromSliderPosition` and a zoom factor
with `sliderPositionFromZoom`. Both clamp to the view's range. In an `onZoomChange` handler,
update the slider with change notification disabled.

**Resizing keeps the crosshair at the same fraction of the preview's width and height.** The zoom
stays fixed. With no pixel selected, the center of the preview serves as the anchor.

Pictures of any size can be panned away from the center. Panning and zooming keep a margin of the
picture in view. The bare part of the view shows gray squares at half brightness, lined up with
those under the picture.

- **A mouse press** sets the crosshair position to the exact point in the picture. Dragging pans
  the picture with that point selected. Moving the pointer alone leaves the selection in place.
- **The wheel** zooms about the exact crosshair position. Over the picture it first sets that
  position from the pointer. Outside the picture it keeps the previous position.
- **A context menu** raised by a mouse press is about the pixel under it, which the press selects
  first. One raised from the keyboard drops at the crosshair. The view fills no menu - the
  application builds its own from ContextPopupEvent.

Below 400% a device pixel blends the four picture pixels around it; from 400% each picture pixel is
drawn as a block. A translucent pixel is laid over gray squares.

**The crosshair is drawn through the center of the picture pixel containing its position.** Its
arms are one device pixel wide and reach 24 design units each way. Each device pixel contrasts with
the color beneath it. PictureView::selection and selectedColor report the containing pixel and its
color. Calling setSelection places the zoom anchor at the center of the specified pixel.

## SliderButtonMark

- `Magnifier` - a glass with a plus or a minus, for a size being changed.
- `PlusMinus` - a sign in a ring, for a value being nudged.

Call `slider.setMagnifierHandlesVisible(true)` to draw handles on the magnifiers. The default
shows just the lenses. This setting only applies to `SliderButtonMark::Magnifier`.

## ColorSlider

**`channelValue()` reads the channel in the edited color.** When the application changes that
color, call `syncFromChannel()` to update the thumb and the reference notch. The default keeps
change notifications off. Pass `true` to notify listeners if the thumb position changes.

Call `invalidateColorRamps()` to redraw the full range and the fine adjustment range
on their next paint. The slider keeps a separate bitmap for each range.

`appendValueText(text, phase)` appends the hue in degrees or the saturation or lightness
as a percentage. During `EventPhase::Calculate`, it uses the maximum value so the label
has room for the full range.

## ColorSliderGroup

**The group connects sliders that edit the same color.** A change on one slider invalidates
the other sliders' color ramps. An `onChange` handler on the group receives the originating
`SliderChangeEvent`.

## FineAdjust

The finer slider spans a tenth of the range around the value, kept inside the ends. It is as long
as the slider - at least 200 design units - so the same travel moves the value a tenth as far.

- The slider reports each position through its own OnChange, and answers positionHeldByPointer
  while the pointer holds the finer one.
- Releasing the pointer raises the slider's OnSettle, closes the popup and keeps the value.
- Escape puts back the value the popup opened on. Return, or a mouse click outside, keeps it.

A handler that stops OnContextPopup answers the click instead, and a disabled slider opens nothing.
The finer slot is drawn through the slider's paintSlot, so a ramp shows its part.

## SliderSettleEvent

**A hold is over.** OnChange reports every step of a drag or of the edit mode's arrows, and this
event states where they left the position. It serves a listener that treats a hold as one thing,
such as an undo step or a save.

- Raised on the release that ends a hold on the thumb or the slot, and as the edit mode is accepted
  after its arrows moved the slider. `pressPosition` is where the hold began.
- A press while the arrows hold the position carries their hold on, and its release ends both.
- Escape puts the position back where the mode found it. Back where the hold began, the change is
  held too, and no settle follows.
- A scroll button or a setter ends the arrows' hold with a change of its own.
- A hold that ends where it began raises nothing - a drag called off among them, see SliderBase
  pointerStrayed.
- The wheel, a setter, or an arrow under EditModeSwitching::No raises OnChange alone.
- A finer slider's hold counts as the slider's - see FineAdjust.

## SliderBase refreshThumbAndButtons

After the range or position changes, this method aligns the thumb and invalidates the
child controls' states. During a press on the thumb, the drag handler sets its position
directly and this method skips the update.

## SliderBase pointerStrayed

**A drag reaches only so far.** Past that the drag is called off: the position goes back where the
pointer took it, and the thumb with it. Brought back within reach, the thumb follows the pointer
again. A release past the reach keeps the position the drag began on, and raises no settle.

- The reach is the control's rect, grown by its thickness eight times to either side and three times
  past either end. A thickness under 17 counts as 17, scaled.
- A press on the slot is called off the same way, back to where the position stood before it.
- A finer slider called off puts the slider it came from back on the very value it was taken at.

## ColorNotation

`formatColor` writes a color as plain text in the selected notation. `parseColor` reads that
notation. `nameOf` returns the label shown in the notation picker.

`appendFormattedColor` adds the digits to a Text, with each channel in its own color.
`styledColorText` returns that value in the readout's code style. `colorReadoutText`
also includes a swatch.

**The notation sets the channel order.** HexRgba and HexBgra put alpha last. HexArgb puts it first.
DecimalRgba writes four bytes separated by spaces. CssHexRgba writes #RRGGBBAA, including the
alpha digits for fully transparent and fully opaque colors.

**C++ literals start with 0x.** CppRgb writes 0xRRGGBB and CppArgb writes 0xAARRGGBB.

**Delphi literals start with $.** DelphiTColor writes $BBGGRR and DelphiTAlphaColor writes
$AARRGGBB.

ClaFi uses ScalarSerializer<Color> to write colors to a document.

## ColorEditEvent

Read `color()` on the dialog to get the current color. The event carries no color value.

## ColorEditDialog

`originalColor()` returns the color supplied to the constructor. `hasColorEdits()`
returns true while any slider differs from its initial value.

- **Drag the title to move the dialog.** It opens under its owner and stays where the user moves it.
- **The HSL sliders edit the RGB channels.** The three ColorSliders share one Hsl through a
  ColorSliderGroup, so a move on any of them redraws the others' ramps. A notch above each slot
  marks the value it was given.
- **Opacity edits the alpha byte.** Its percentage starts at the supplied pixel's opacity.
  The RGB channels keep their values as opacity changes, including at zero.
- **The preview** shows the color as a ring and as a bar over a run from black to white, so it
  reads against both ends.
- **Original** and a swatch of the given color appear on the bar once the color has moved, and
  go when it is back.
- **Copy** supplies ClaFiHsl, plain text in the selected ColorNotation and a 32 by 32 pixel PNG
  of the displayed color.
- **Close** dismisses the dialog.

## ColorEditor

Call `setColor()` to set the starting color and reset the sliders. A `Color` preserves
its RGB and alpha bytes. An `Hsl` preserves the slider values, including the hue of a gray.
Read `originalColor()` for the starting color and `color()` for the current color.
`hasColorEdits()` returns true while any slider differs from its starting value.

The swatch and sliders scroll together. Copy and the notation selector occupy equal widths
in the lower-right corner of the scroll box.

The combo box beside Copy shows the swatch and the text Copy writes. Click it to choose
a notation. Read the current notation with `colorNotation()` and set it with
`setColorNotation(notation)`. A change raises `ColorNotationChangeEvent`. Use
`onColorNotationChange` to subscribe on the editor or the dialog.

## ColorNotationPicker

The control shows the supplied color in the selected notation. Click it to choose a notation.
Its callback receives the new notation. Call `setReadout` to update the sample and notation.
`pickColorNotation` opens the same menu and returns the selection or an empty optional
if the user dismisses the menu.

WhatsClip uses this control beside Copy in Color preview and with a fixed sample in Settings.

## FlexSpacer

It takes what its lane has over. Two either side of an item center it, and two at one end share
what is left.

**A lane is as long as its stack was granted.** In a stack that wraps, or one nothing stretched,
the spacer keeps the size it was given. See Control::fillsLane.

## WithInPlaceEdit

    class ThemeButton : public WithInPlaceEdit<Button> { ... };
    tile.onAcceptEdit([](AcceptEditEvent& event) { ... });

**The host supplies only a sink.** The editor covers the rect the host lays its text out in, so it
lands on the text and wraps the same way.

- **F2** requests the editor directly. Enter and Space click the focused control.
- **A mouse click on the text of the current control** opens the editor one double-click interval
  after release. A double click cancels the pending edit. The click that picks a control leaves
  the editor closed.
  If a parent refuses the first click, the second can still request the editor.
  See Control::canOpenPopupImplicitly.
- **StdActions::rename** is answered, so any menu item or toolbar button presenting it renames the
  host.
- **EditorAccess::ReadOnly** opens the full text for selection and copying. The control leaves
  the Rename action unclaimed.
- **editorSuggestions** lists items under the box as the user types - see SuggestionList.

## WithInPlaceEdit editingIsPrimaryAction

**The default is `false`.** On a document tile, Enter and Space open the document.
F2 edits its name when the file can be renamed.

Return `true` for a field that edits on the first click. Enter and Space then open the
editor with the current value. With `EditorAccess::Editable`, typing a printable character
other than Space replaces the initial text, even when the editor opens after layout.
The host receives any input the editor declines.

## WithInPlaceEdit openEditor

**Connect onEditFinished before calling openEditor.** The editor can finish inside the call
or open after layout. Both cases return true. A false return means the request was declined
and there is no event to wait for.

Pass typed text to replace the initial value. To validate the result, handle onAcceptEdit.

## Tree

`TreeNode::containsRow(row)` accepts the header and descendants in the node's rows, including
nested branches. It returns false for a null pointer.

**Every row is one line of body text.** Where the tree's width is given from outside - a pane the
window sizes, a bar of stated width - the tree measures that line once a pass, and a row is shaped
only when it is painted.

- A row needing more than a line - a larger style in its text - states its TextFormat, and is
  measured whole.
- A tree whose width is its content's - a bar fitted to it, a scroll box carrying it across -
  measures every row.

**A tree follows the user as a container of its own**, keeping the current row. Built with
FocusScope::No, NavigationReach::No and MouseFocus::Parent it stands in the container above it
instead, as a grid does - see Grid: its rows are that container's items, and Up, Down, Home, End
and the page keys travel out of it.
A node shut over the current row makes its header the row either way - see Expander.

Pass `ItemDragMode::ReorderSiblings` to `addNode` to let users reorder the node's child rows.
Use `rows().onItemReorder` on the node to receive ItemReorderEvent.
For a custom row derived from TreeItem or a custom header derived from TreeNodeHeader,
pass `std::type_identity<Kind>{}` before the constructor arguments.

## Callout

**A callout holds blocks of its own** - paragraphs, list items, code - added to blocks() one under
another, the set's spacing down apart. Its kind is a MessageIcon, which picks the callout element
it wears - see calloutElementOf - and its mark: the badge a message of that kind leads with.

**A MessageBar is a callout too**, in the same element and set, holding one message and its
answers in place of blocks.

**The theme states the rest.** A tint is the element's surface, a frame its border, and a band
the set's band in the color of the element's Band rules - see ControlMetrics band. The set's
spacing across stands between the mark and the blocks.

## CalloutShape

- `Marked` - the mark in a bar of its own at the left, at the top beside the first line.
- `Banner` - a line naming the kind, its mark first, over the blocks.
- `Plain` - the blocks alone, the kind told by the colors.

**The shape is the caller's, the look the theme's** - a document picks one shape for all its
callouts, and a theme the colors and sizes every shape is drawn in.

## CodeBlock

**Select CodeView in the application build.** List `CodeView` in `<target>.bricks.txt` and
import `ClaFi.Controls.CodeBlock`.

**The block uses `ArticleElements::CodeBlock`.** The CodeBlockStyle brick provides the style.
Its rules and sizes set the tint, frame and band down the left edge. The CodeView returned by
`body()` has no surface of its own and starts read-only.

## DoDont

**Select Article in the application build.** List `Article` in `<target>.bricks.txt` and
import `ClaFi.Controls.DoDont`. The brick provides `ArticleElements::Do` and
`ArticleElements::Dont`. It also requires the CodeBlock style.

**Two lists, Do and Don't**, each item added to the end of its side with addItem. The do items
come first in every shape.

**Under Columns and Stacked a side wears its element and the theme's set** - Do or Dont, and the
Do and Don't set - so its tint, frame and band are the theme's. The sides stand the set's spacing
across apart, and the items in a side its spacing down. Under Marks the sides wear neither and
run on as one list, every item its spacing down from the last.

**Columns divide the width the block is given**, an even share to each side, so the words in a
side wrap at its share. The spacing is read as the block is measured, so a switch of sizes
reaches it, and a Spacing given to the block stands over it.

## DoDontShape

- `Columns` - the sides beside each other, sharing the width evenly, each under a heading of its
  mark and its name, its items led by bullets.
- `Stacked` - Do over Don't, the same way.
- `Marks` - one list with no surfaces and no headings, each item led by its side's mark: a check
  for Do, a cross for Don't.

The marks are drawn in the Green and Red pigments, as a message's badge is drawn in its own.
