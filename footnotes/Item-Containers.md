# Item Containers

The words that do not fit above a declaration.

## ContainerBase

`hasShownChild()` returns true when any direct child returns true from `shown()`,
even if the viewport clips that child.

**Overlay entries change paint order and clipping only.** addOverlayControl lists a control at
any depth below this container, to paint in a second pass over the other children. Listing one
outside its tree has no effect.

ClippingMode::Standard clips the control to its own bounds, and Unbounded lets it paint past them.
Both stay inside this container's clip.

**The host need not be the parent**: it sets how far the second pass reaches. A grid lists its
header with a container outside the grid, so the header's shadow falls on the page.

Each paint walks a hosting container's children twice: every child in the first pass, and in the
second only the listed controls and the children holding them. A paintChildren override on a
control holding one is called in both passes, and draws content of its own only where PaintEvent
overlayStage is false.

## ContainerBase currentItem

**The item a show enters the container at.** When a container is shown with the focus going into
it - its form's window coming up, or a page control turning to it while the page control holds the
focus - the focus goes into the current item, and to the first stop in reading order where there
is none. Each container on the way is entered by the same rule, so a page whose current item is a
panel lands inside that panel, at the panel's own current item - see FocusNavigator enterShown.

- A form built on a panel whose current item is its left bar opens with the focus on the left
  bar's first stop.
- A dialog opens on its default answer, which is its root's current item - see MessageBoxBase.

**A focus scope moves its current item with the focus**, so a show brings the focus back to the
item the user left. Any other container keeps the item it was given. Tab and the arrows follow a
focus scope's current item alone - see FocusScope.

The item is any control inside the container, or none, and it is dropped when it is deleted.

## ContainerBase takeCurrentItem

**A window's root takes what no container below it took**, as the item a show enters the window at.
Control::makeCurrentItem on a control with no focus scope above it names where its window opens,
so code says it before the window is shown - the focus itself lands only in a window that is up.
A container that is not a root answers no, and the question goes on up.

## StackBase

**One current item**, the one every container keeps - see ContainerBase currentItem. A PageControl
shows its page through it, and a TabStrip its open tab. For several items selected at once, see
StackView.

**Current is not focused.** The item stays current while the focus is anywhere else, so its cue,
VisualStateIndex::Current, is not gated on the keyboard.

**A focus scope moves the current item itself**, following whatever the user acts on - a click,
or the focus arriving from the keyboard - holds the focus for it, and answers for which of its
items is selected - see FocusScope. A container whose current item is settled elsewhere is no
scope. A page control keeps the selected page as its current item.

**A container standing in a focus scope is no scope of its own.** A grid on a page that keeps the
current item is built with FocusScope::No, NavigationReach::No and MouseFocus::Parent: its rows are
the page's items, one selection stands on the whole page, and the arrows and the page keys travel
over every item the page holds - see Grid. A tool bar standing in one is built the same way, through
ToolsProps - see ToolBarBox. Code that picks an item calls Control::makeCurrentItem on it, which
reaches whichever container keeps the current item, and a set the page keeps holds the rows of every
grid in it - see StackView.

**What the current item leaves is told** - see Control nestedCurrentItemChange - so a grid the
item has left drops its selected cell. The focus a container holds moves with its item, and the
move is told as any other - see Input focusDelegateChanged.

## SingleSelectionStackView

**A choice can stay selected while the user moves the keyboard focus.** Set
`CurrentItemSync::OnFocusLoss` to make the first selected child current when focus leaves the
view. The default is `CurrentItemSync::Manual`.

**Call `syncCurrentItemToSelection()` after changing the selection from code.** The view
checks its direct children in order and clears the current item if none is selected.
Pass `ScrollIntoView::Yes` to scroll the selected child into view on the next layout.
The default is `ScrollIntoView::No`.

## StackPanelBase

**Orientation sets the direction of each lane.** A horizontal lane is a row and a vertical
lane is a column. With wrapping enabled, the stack starts a new lane when the next item
would exceed the available length or the item count determined by LaneSize.

ItemSizing controls how the items share the lane. Pass `ItemDragMode::ReorderSiblings` to
let users reorder items in a single row or column. Use StackPanel to add child controls directly.

## StackPanelBase nextItem

**The search leaves focus and the current item unchanged.** It starts after `from` when
`forward` is true and before it otherwise. Pass `nullptr` to include the first child when
searching forward or the last child when searching backward. The search returns `nullptr`
when it reaches the end without a match.

**The predicate decides which children qualify.** It receives each child by reference.
Use `&Control::holdsNavigationStop` for keyboard navigation. To move a highlight, accept
only the rows that can show it.

## Expander

**Shut over the container's current item, its header stands for the item.** A section on a page
that keeps the current item is shut from a row inside it, and the header is what the next key
moves on from.

## ToolBar

**A horizontal StackPanel wearing the ToolBar style**, its padding, spacing and radius the
style's. It is a focus scope the arrows walk and a mouse press enters, and the buttons in it decide
for themselves whether a press takes the focus - see ToolButton. A caller's props stand over the
defaults, so a vertical bar is the same control.

## ToolBarBox

**A panel whose top bar is a ToolBar held against the top of the view** while the body scrolls
under it, as an Expander holds its header - see WithHeldHeader. The box builds the bar; a caller
fills it through tools() and gives the box its body. It carries no caption and no chevron: a named
section that opens and shuts is an Expander, and a tool bar box stands in its body.

**The bar's props go in a ToolsProps bundle ahead of the box's own**, and stand over the ToolBar
defaults. A box standing in a focus scope passes FocusScope::No, NavigationReach::No and
MouseFocus::Parent, so the bar's buttons are that scope's items rather than a scope's of their own.

**An action presented in the bar is answered on the box.** Action subject walks from the presenter
first, so a handler connected on the box claims for the bar's button and for a key pressed in the
body alike, and a button of another box never reaches it.

## CanFocusItemEvent

Asked of every item that could become current. `canFocus` starts as the container's answer, and a
handler that knows more can change it.

**Selection is a separate question** - see CanSelectItemEvent. A rubber band asks only that one,
and a container with no selection asks only this one.

## CanDragItemEvent

**A fixed row stops its siblings from crossing it.** The `stack` asks about the pressed `item`
and the siblings around it. Set `canDrag` to false to keep an item in place.

## ItemReorderEvent

**The destination index refers to the resulting order.** The `stack` reports the moved `items`
in order. The zero-based `destinationIndex` identifies the first one. A drag raises this event
on release if the order changed. Defer any work that deletes the controls until the release
handler returns.

## StackPanelBase moveItemsToIndex

**This method works in every drag mode.** The stack moves the items together
in the order supplied and raises ItemReorderEvent. Moving B and C to index 2 in A, B, C, D
produces A, D, B, C.

## Stack

**LaneSize breaks the lane**, in the measure and in the align alike. A stack of four to a lane
never takes a fifth, however much room its host gives - the room goes around the lane. A length
too short for four breaks the lane sooner. Hidden items take no place in a lane.

ItemSizing::Equal cuts the lanes into equal shares - see ItemSizing.

### Filling the lane, and filling across it

A wrapping stack hands out the room it was given beyond what its lanes take.

- **Across the lanes** - the room left once every lane is at its own thickness goes to the lanes
  in equal parts. A list in a window wider than its columns fills the window.
- **Along the lanes** - only where the stack itself fills that way: HorizontalAlign::Fill for
  rows, VerticalAlign::Fill for columns. The room goes to the items that fill the same way. What
  the length has over the longest lane is divided by the most such items any lane holds, so every
  one of them grows by the same amount, the lane holding the most ends at the length, and a short
  last lane stays short.
- **An item aligned to an edge takes none of it.** It keeps the size it measured and its place in
  the lane, and a lane of such items leaves the room at its end - the items stand packed.
- **A lane holding an item that fills the lane** hands all its room to that item, whatever the
  stack's alignment - see Control::fillsLane and FlexSpacer. Several such items share it evenly.

### A wrapping stack and the length it is given

**The lanes break at the length the host gives** - the width for rows, the height for columns -
where that length is the host's to give. The stack remembers the length its last layout broke the
lanes at, and the next measure breaks them there. A changed length asks for one more pass through
AlignEvent::invalidatePass, and that pass returns the same length.

- **In a window**, a stack that fills its host breaks its lanes at the length the window gives.
- **In a host sized by what it holds**, the stack keeps its lane count. That host has no length
  of its own to fill yet.

A stack of columns in a side bar is the first kind: the window sets the bar's height, the columns
break at it, and the bar is as wide as the columns that makes.

**A first open shows the lane count's answer, then the length's.** The window is placed from the
first answer, and the pass that lays the content into it brings the length. A page that comes out
shorter keeps the window it asked for.

**Any bound carried over from the last pass needs three guards** - this length, and the viewport a
ScrollBox states for its body (see ScrollBox::adjustChildMetrics):

- **Stored in design units**, with the scale that laid it out. Kept in pixels, it would latch a
  form taken to 250% and back at a fraction of its length.
- **Kept only where the length is given from outside**, asked all the way up - see
  Control::isHeightGivenFromOutside. Where a control keeps the size it measured, the bound comes
  from the thing it bounds: the rows wrap, the stack narrows, the next pass wraps that, and a
  Left-aligned stack walks from five items a row down to two.
- **Set aside while the form measures for a window** - FormBase::isMeasuringPlacement. A form
  held to the size it was last given could never grow.

### A column on a box that scrolls

**A stack of columns on a box that scrolls vertically breaks only at its own maximum.** The box
hands its body the viewport whatever the body measured, so the stack is granted at least the
height it measured, and the align cuts the lanes the measure counted. It remembers no length
either - see ScrollBox::isChildHeightGiven. A list that scrolls never turns into one that flows
sideways.

- ScrollBars Both, Vertical and Auto scroll the height.
- ScrollBars::Horizontal hands the viewport as the height, and the columns break at it: a list of
  columns flowing sideways.
- A stack of rows takes none of this: rows break at the width by design, and the measure already
  runs against it.

### Navigation

**A step along the lanes goes to the next item in the order**, so in a wrapping stack it runs on
from the end of one lane to the start of the next. **A step across them goes to the item of the
next lane nearest the line** - see NavigationStep. A stack of one lane hands a step across it to
its host.

**The lanes are read off where the align put the items.** An item starts a lane where it goes back
along the lanes and stands past the whole of the item before it across them. Hidden items are not
read.

## ItemPreviewMode

**Both modes follow the current item.** A click, a key press or a call to `setCurrentItem()`
can change it. Set the mode when creating the stack or call `setItemPreviewMode()`.

- `CurrentItem` is the default. Moving the pointer alone leaves the preview unchanged.
- `CurrentOrHoveredItem` also previews the item under the pointer. Crossing a gap keeps the
  preview in place. Leaving the stack returns to the current item if there is one.

## StackViewBase ItemPreviewEvent

**Use `onItemPreview` to show an item before the user chooses it.** `event.itemsView` is the
stack and `event.item` is the control to preview. The event leaves the selection unchanged.

`previewTarget()` returns the target as soon as it changes. The stack waits 110 ms before
raising the event. A different target restarts the delay. While the form is scrolling, the
stack waits another 110 ms at each tick. Removing the target cancels the pending preview
and makes `previewTarget()` return `nullptr`.

## LaneSizing

**A ceiling is spread, a count is not.** Under `UpTo` every lane but the last holds the same
number: eleven items under a ceiling of ten make lanes of six and five, where `Exact` makes ten and
one. Hidden items are not counted.

## ItemSizing

**EqualFit** divides a wrapping lane into equal shares. When even one preferred share exceeds
the available length, it gives that item the available length. List and Tiles use this to fit
a single column in a narrow list.

**Equal hands every item the same share of the lane**, whatever it measured - a row of answer
buttons reads as one band.

- **A single lane** measures as the largest item times the count, with the gaps. Divided from the
  natural total instead, Save, Discard and Cancel would get three shares too small for Discard.
- **A wrapping stack** cuts every lane into the same number of shares: as many shares of the
  largest item as the length holds, capped by LaneSize, and at least one. A short last lane keeps
  the tracks above it and leaves its spare shares empty. The measure is unchanged.

**The share is a box, not a size.** An item that fills takes the whole share; one aligned to an
edge or centered keeps its own size inside it. Filled items all come out the same width.

## PageControl

**Select a page with `setCurrentItem(page)`.** Each page keeps its own `visible()`
setting. Calling `show()` on an inactive page leaves the selection unchanged. Focusing
a control on another page selects that page and its bound tab. Only the current page
can be painted. Call `setCurrentItem(nullptr)` to clear the selection.

**The focus goes with the switch.** A page control holding the focus - a container holds what its
child holds, so this is a focus in the page that shows - enters the page it turns to as a show
enters it: at the page's current item, else at its first stop - see ContainerBase currentItem. A
focus elsewhere, in the tab strip or a sidebar, stays where it is.

**A replaced page is shown before its predecessor goes.** A page deleted while it holds the focus
drops it, and nothing is told; a page hidden by the switch still holds it when the page control
reads where the focus is. So the successor is added and shown first, and the page it replaces is
deleted after.

## PageSizing

Both modes exclude pages hidden with `hide()`. `CurrentPage` measures the current page
when shown. `AllPages` uses the maximum width and maximum height across eligible pages.
A wide page and a tall page can each determine one dimension.

With `AllPages`, the control measures inactive pages once and repeats the measurement
when a page is added or removed, its visibility changes, the scale changes or the text
engine's layout generation changes. If an inactive page grows on its own, the control
keeps the cached size until it measures the page again.

## TabPlacement

`TabbedBox` places its strip on the left by default. Pass `TabPlacement::Top` or
`TabPlacement::Bottom` to put it above or below the page. A standalone `TabStrip` defaults to
`TabPlacement::Top` and supports all four edges, including `TabPlacement::Right`.

Use `tabStrip()` to access the strip. `TabStripPadding` and `TabStripSpacing` override the
defaults for its view mode. Call `addTabFor(page, caption)` or pass `Page{ page }` to
`addTab()`. Use `tab.setPage(page)` to assign a page later. A standalone strip and a
`TabbedBox` both follow the selection in the page's `PageControl` automatically.

## Tab

**A press opens the tab and leaves the focus where it is.** A focus in the page goes on to the page
the tab opens - see PageControl - and a focus anywhere else stays there. The keys still reach the
tab.

**Every tab is its strip's item, whatever MouseFocus it answers.** The strip takes each tab it holds
as an item, and a press makes the pressed tab current. A tab that is to take the focus on a mouse
press states MouseFocus::Self.

## TabStripBase::adjustMetrics

**A Tab strip pads its outer side only**, away from the page. The open tab's line runs along the
inner edge, where the page starts, and a padding there would lift the line off the page.

- **Along the strip** - the padding is the room the tab line runs on past the first and the last
  tab, at both ends.
- **Across a Tab strip** - the padding is on the outer side. The spacing is the gap an item other
  than a tab keeps from the line - a button or a check box among the tabs. Tabs reach the line
  whatever the spacing.
- **A ToolButton strip** - the padding is on every side, and no item keeps a gap from a line.

**The strip lays the outer padding out itself**: `padding()` is the stated value, while
`scaledPadding()` is the layout's, zero across a Tab strip. The paint, the hit test and the tab
line all find the inner edge.

## ScrollBox::isChildHeightGiven

The box scrolls the body's height under ScrollBars Both, Vertical and Auto. A walk up from inside
the body then ends at the body, so nothing in it takes the viewport height as a bound - see
Control::isHeightGivenFromOutside. A wrapping stack of columns in it breaks only at its own
maximum, and the box scrolls it.

## Control::isHeightGivenFromOutside

**The walk climbs while each control fills downwards and its parent hands it its height.** It
answers yes only when it reaches the root of a form that lays its content into its window -
AutoFit::No. Anywhere else the height is the content's own answer.

A parent reads the height off a child, rather than handing one down, in three places:

- a column stack, for an item that does not fill the lane - see Stack::isChildHeightGiven;
- a panel, for its top and bottom bars - the side bars and the body get the slot's height;
- a ScrollBox, for a body it scrolls vertically.

**isWidthGivenFromOutside is the same walk across**, with one more stop: a control whose width a
PreferredSize states ends the walk as given - a bar the pointer sized. A fit states none for the
pass that measures the bar's content.
