# Controls Base

The words that do not fit above a declaration.

## ButtonLayout

`TextOnly` shows the caption. `IconOnly` centers the icon. `IconLeft` places it beside the
caption. `IconTopLeft` and `IconTopCenter` place it above the caption. `IconBottomLeft` places
it below. The last three layouts measure a wrapping caption at the icon's width.

`IndicatorPlacement::TopLeft` reserves space beside the content for a selection indicator.
`IndicatorPlacement::OverlayTopLeft` draws it over the content.

## ButtonBase

A standalone button accepts `ButtonLayout` and exposes `setButtonLayout`, `setIconSize` and
`setIndicatorPlacement`.

Use `bindChoiceState` to read selection independently of activation. See StatePropagation
for the order of state listeners.

## ButtonBase bindChoice

**The first callback reads the selection and the second applies the choice.** The second callback
can take a `ClickEventBase&`. Use ChoiceBindingOptions to control activation and refresh.

## ChoiceBindingOptions

**The binding checks `enabled` when reading state and again on activation.** The predicate is
optional. Set `pickOnContextClick` to include mouse context clicks. A keyboard context request
leaves the choice alone.

`ButtonBase::bindChoice` calls the callback for a selected choice by default. Set `repeat` to
`RepeatChoice::Skip` to ignore a repeated choice. `RadioButton::bindChoice` skips it by default.

## ChoiceRefresh

- `Manual` leaves updates to the caller. This is the default for `ButtonBase::bindChoice`.
- `Self` refreshes only the button.
- `SelfAndSiblings` refreshes every child of the button's parent, including the button itself.
  `RadioButton::bindChoice` uses this setting.

## StatePropagation

**This setting applies to listeners on the same control.** `Continue` lets later state listeners
run. `Stop` skips them. A control with its own state listeners ends the query before it reaches
the parent in either case.

## CheckBox

**Use `CheckBox` with `bindChoice` when the value belongs to the application.** For a value held
by the control, see StatefulCheckBox.

`leftAlignedChoicePadding(group)` returns the vertical padding of a list item with zero
horizontal padding. It applies to both check boxes and radio buttons.

## StatefulCheckBox

**The initial value is `Checked::No` unless you pass `Checked::Yes`.** Read it with `checked()`
and change it with `setChecked()`.

## ButtonSurface

Document items and ComboBox dropdown items share the drawing and input code here. Their
containing controls choose the layout. The item exposes the effective `buttonLayout`, `iconSize`
and `indicatorPlacement` for reading.

When measuring a wrapping caption, the button accounts for the space taken by a side icon,
the selection indicator and the secondary part of a split button. Use `WordWrap::No` to
measure the caption on one line at its own width.

`showsCaption()` reports whether a button lays out its caption. A caption on a visible dropdown
strip counts. A hidden caption can supply a caption-only tooltip.

## ButtonSurface nestedClick

**A mouse click on the selection indicator is the button's click, with Ctrl held.** The indicator
answers ClickTarget::Self, so the click is raised on it and walks up to the button, which raises its
own ClickEvent from here - the one a derived class and OnClick listeners see - and lets the walk go
on with Ctrl set, so a stack above takes the item in or out of the selection and leaves the rest of
it alone.

**A handler that stops the button's click spends the whole click.** The walk above the button
stops with it, and a handler that deletes the button stops its click, as any click handler that
deletes its control does - see ClickEvent.

**A double click on the indicator is spent in nestedDoubleClick**, so a host that opens on a
double click stays closed when its mark is pressed twice.

## PanelBase

**A panel's own text in the body slot** - `TextPlacement::Body` - wraps at the slot's width. That
is the width it remembers for the next measure - see Control::textWidthLimit.

**A step moves between three rows** - the top bar, the side bars with the body between them, the
bottom bar - and sideways only along the middle one. The middle row is read at the step's line,
so Down from a top bar lands on whichever of the three stands under the item it left. A splitter
is no stop.

## PanelBase bodySlotSettled

**State what the body needs about its slot here** - it reaches the body on the same pass. The
slot's width is final by then. Called whether or not a body is in the slot.

## PanelBase bodyExtent

Asked right after bodySlotSettled, and only by a panel with a dictated height -
`VerticalAlign::Fill`, or hosted as a body. A panel growing to hold its body lays it out at the
slot's size.

ScrollBox states the room past its body's end here - see ScrollBox::bodyExtent.

## PanelBase createSplitter

Dragging the line resizes the bar. A double click fits the bar to its content, as fitBarToContent
does.

**Create the bar first** - one splitter per bar, and none beside the body. It shows and hides with
its bar.

**The bar keeps its metrics.** A drag or a fit sets only the bar's preferred size, so `MinSize` and
`MaxSize` still clamp it. A `PreferredSize` on the bar is where it starts.

**The body keeps its floor.** A drag stops where the body reaches its floor, and a panel made too
small for both cuts the bar instead, down to the bar's own floor. The extent stays what was
stated, so the bar comes back as the panel grows.

**Keep the split through OnBarResize.** Store the extent it carries, and hand it back with
setBarExtent.

The line sits in the spacing gap, and widens it only where the spacing is thinner than the line.

## Splitter

Made by PanelBase::createSplitter. **It answers the mouse only** - the focus skips it and no key
moves it. It is drawn in the Divider colors, and the pointer over it shows the resize arrow for
its direction.

## SplitButtonBase

The part has an action of its own - a dropdown strip, or a tab's close button.

**The base owns the part and its room.** A click on the part goes to secondaryClicked instead of
OnClick. The derived class creates the part and answers secondaryClicked.

**SecondaryPartPlacement puts the part right, below or left.** A part on the left moves the caption
and the icon along. A control with a part on the left carries no selection indicator - the
indicator stays where ButtonBase puts it.

## MessageBoxBase

A derived dialog can use `promptBox()` to access the message or input text and
`messageScrollBox()` to access the scroll box around it. The icon and the scroll box
share the panel returned by `messagePanel()`. Call `addAnswer()` to add a button and
its click handler to the bottom row.

To use the same layout in another dialog, import `ClaFi.Controls.DialogTitle` and add buttons
to `createBottomBar<DialogAnswerBar>().buttons()`. Use `DialogAnswers` on its own for an
equal-width row inside an existing bar.

By default, the dialog opens under the control that raised it. Call
`setPlacement(FormPlacement::Center, owner.form().geometry())` before `execute()` to center
it over the owner's window.

**The first answer is what the dialog opens on**, as the root's current item. A dialog opening on
another calls makeCurrentItem on it once its answers are in - an answer, or the box where the
answer is the text it holds.

**The bars are full bleed** - each states its own colors and padding.

**The text is a `Text`**, so it can mark the words it is about - a theme, a file. With nothing to
mark, write `Text{ L"..." }`.

**Build it on the stack, fill it, run it.** The derived execute() returns once the dialog has
closed, so nothing outlives the call.

**It is a popup**, so it is safe to raise from inside a click. A mouse press on the form behind
closes it before that press acts. A dialog window would leave that form live while the question
stands.

**The title drags the window, and the window may be sized.** A press on the title is a press on the
window's caption, and an edge sizes it. The first move or size keeps both the size and the place:
the dialog stops following the control it was raised from - see FormBase setUserResizable.

**The text takes the room the user gives it.** The width that keeps a long question wrapping in a
readable window stops being a limit once the frame is the user's, and the scroll box shows what is
taller than the window.

## DropdownControlBase

**The derived class supplies the popup** in `showDropdown`. Override
`openDropdownOnPrimaryClick` to open it from the main face as well as the strip.
Override `hasIndependentDropdownAction` when the strip has a separate command.

- `canOpenDropdown()` reports whether the strip is visible.
- `openDropdown()` opens the popup if the strip is visible. F4 and Alt+Down do the same.
- `isDropdownOpen()` reports whether the popup is open. A second click closes it.
- `dropdownOpenFactor()` gives the animated position of the mark, from 0 (closed) to 1 (open).

## EndIcon

**OpensWindow marks a command that opens a window of its own** - a box with an arrow leaving its
corner. It replaces a trailing ellipsis, so a caption carrying it drops the three dots.

**A regular button lays out the mark after a flex space in its text.** Buttons stretched to one
width line their marks up on the right. A button sized to its caption puts the mark after the
words. A MenuItem puts its mark in the menu's trailing column.

## WithBody

The body stays a separate child, which the host places, clips and hides on its own. A
Form<ControlClass> differs: its content is the whole client area, and the form is outside the
control tree.

**Each props bag holds a prop type once**, since props route by type.

## WithHeldHeader

**The header is an overlay control** whose entry goes to the host Control::heldHeaderHost names -
the body of the box scrolling the container, the way a grid's header row does. What the header
draws around itself then lands on the body it is held over rather than stopping at the container's
edge, and a header nested in another's body is painted in the same pass before the outer header,
which is what a nested header being pushed away slides beneath. A host with no overlay list leaves
the container hosting the entry itself.

**The header states its own shape** - the IsHeldHeader concept: a silhouette taking the host's
paint event and the header's rect, which the backdrop and the shadow of a held header are laid on -
see PaintEvent paintHeldBackdrop. An ExpanderHeader squares its bottom corners over an open
section; a ToolBar rounds every corner.

**Call holdHeader once after creating the header.** The bottom edge of the last visible row
pushes the header away as the grid scrolls. Expander, Grids::RowExpander and ToolBarBox
override headedBody to use the bottom edge of a single body.

**The container can control how it paints the rows.** Override paintHeadedChildren to change
the traversal. GridBase uses StackView to paint the visible rows and the selection rectangle.

## WithEditMode

**Outside the mode the control is an item of the page it stands on.** The keys travel past it to
the page - the arrows, Home, End, the page keys - and the mode's own look is off. Return, with no
modifier, a mouse press or a menu asked on the control turns the mode on; Escape and the focus
leaving turn it off, and so does EditMode::No from code. A popup opened on the control - an edit
menu, a link's menu - takes the focus for a while and keeps the mode up.

**A slider's mouse press leaves the mode off** - see WithEditMode mousePressEntersEditMode. The
press drags the thumb, and the drag settles as one step when the button comes up. Return turns
the mode on for the keys.

**The mode is shown by an indicator along the control's bottom edge**, in place of its ring. It
is the band the control's size set states, in the color of the rules reading Edit - see
ControlMetrics band. It thickens and fades in as the mode turns on, drawn over the frame, and the
ring gives way by as much - see AdjustPaintEvent replaceRing. Its tips run out into the frame's
stroke, and fade out on a slider, which draws no frame. A control under EditModeSwitching::No is
in the mode throughout and wears its ring.

**A slider's thumb is current while the mode is on**, and hot while the keys drive it in a focused
window - the looks of a focused control, on the part the keys move.

**In the mode the host's keys apply**, through editModeKeyDown, and they are asked first: Return
on a link at the caret is the box's before it is the mode's. What the host leaves, the mode
answers: Return accepts and turns the mode off, Escape rejects and turns it off. A host that
takes line breaks - see WithEditMode takesLineBreaks - types Return as one, so the mode leaves it
alone there. The character the Return that turned the mode on leaves behind is not typing.

Override `returnSwitchesEditMode()` to return `false` when Enter should click the field
to open a separate editor. The host still gets the first chance to follow a link at the caret.

**Accepting and rejecting are the host's**, through editModeEntered and editModeLeft. A box typed
into keeps the text the mode opened on and puts it back on Escape, as an edit of its own. A slider
keeps its position, and its arrows reach a history as one step when the mode is accepted - see
SliderSettleEvent. A read-only box has nothing to put back: its mode is a caret mode - arrows to a
link and Return to follow it, Return off a link or Escape to leave.

`editModeEntered` receives an EditModeTrigger. A text box selects all its text when the
user enters edit mode with Return. A pointer press places the caret at the press.

**A search showing a match in a box turns the mode on**, so the match stands selected, and takes
it off again as the search moves on.

## WithEditMode takesLineBreaks

**Its own answer, not wrapping.** A box wraps the words it is given whether or not it lets the
user type a line break, so the host says outright. The default is no: in every control the mode
switches, Return accepts.

## EditMode

The mode as it stands. Under EditModeSwitching::No it is Yes from construction and stays so.

## EditModeSwitching

- `No` - the control is in edit mode throughout: a box in a dialog, a code editor, a search
  field. The default for a box.
- `Yes` - the user turns the mode on and off - see WithEditMode. A box on a page walked with the
  keys, and every Slider unless the caller says No: a slider stands among other controls, and
  its arrows are the page's until Return.

## EditModeTrigger

A host that enters edit mode in its own event handler passes the trigger to `enterEditMode`.
For example, TextBox handles a context menu request before the base class and passes
`EditModeTrigger::PressOrContextMenu` to preserve the caret position. When a search displays
a match, `setEditMode` supplies `EditModeTrigger::Programmatic` and the search sets the
selection.
