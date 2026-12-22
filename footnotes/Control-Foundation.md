# Control Foundation

The words that do not fit above a declaration in `Y-Core/Foundation`.

## RichControl

**Events and their `On...` handler properties belong to Control.** RichControl's overrides add its
stored state to an event, then let the base raise it.

`DialogFrame{}` takes the radius and window shadow from the dialog style. A later property
can override either value.

## Control text

**A `ControlText`**, so every write through it moves on the stamp that each measurement and paint
reads. See ControlText.

**A Text given as a property is taken whole while the control's text holds nothing**, the sheet it
was built over with it, so its words are set in that sheet's styles - see StyleSheet. A second Text,
a view or a literal is written after what the text holds, in the text's own sheet.

**Update the stored text when its value changes.** A handler that rebuilds it on every
measurement and paint also changes its revision each time. Use AdjustTextEvent for additions
that depend on the current pass.

`setDisplayText(value, InvalidationScope::Paint)` assigns the text and requests a repaint. Use
`InvalidationScope::Layout` when the new text can change the size of the control. Each call writes
once, so check for equality first when the same value can arrive repeatedly.

Use `setPlainDisplayText(words, scope)` for a string. It keeps the parent style sheet and
sends the control's text change notification. The string can come from the control's own text.

## AdjustTextEvent

**The control gathers text for both measurement and painting.** Use `event.phase()` to distinguish
`EventPhase::Calculate` from `EventPhase::Paint`. Append to `event.text` to keep what the
control supplied, or assign a new Text to replace it for this pass.

When a parent requests its child's text, the child and the parent's AdjustChildTextEvent
share the same buffer. The parent can adjust the result after the child has supplied it.

## Text format

Control returns none - see TextFormat.

**Every path that lays out a control's own text reads it**, next to editProps:

- Control::drawText and Control::measureText hand it to the engine.
- WithTextLayout states it to the layout it holds.
- A TextBox lays its placeholder out over it.
- An in-place editor lays its text out over the format of the control it covers.
- An over-text tooltip repeats it - OverTextAnswer::format carries it to the window.

## RichControl textFormat

**RichControl keeps a format**, and textFormat returns none while it is empty.

- Each TextFormat property composes kind by kind - a later one replaces what an earlier one said of
  the same kind.
- setTextFormat replaces the whole format.

**A derived class states its format as a property**, ahead of the arguments it forwards. The
caller's value then wins for each kind it states, then the most derived class's, down to the base.
setTextFormat in a constructor body would wipe the caller's format, since the body runs after the
caller's properties are bound.

**Stating one invalidates nothing**, as with setColorRules. The caller asks for the pass.

## FormAlignedEvent

`sender()` is the form. **Raised at the end of the pass**, so a handler may read every rect in the
form. A handler may not start a message loop.

**A hidden form is placed by show()**, so this event comes with the form on screen, and a handler
may ignore a hidden form.

## FormBase focusOnShow

**Name a control in the form to receive focus the next time the form opens.** The form reveals
its containing sections, scrolls the control into view, and focuses it. The normal focus entry
applies if the control has been removed or cannot take focus.

`showOrActivate(stamp)` shows a hidden form. For a visible form it restores a minimized
window before requesting focus with the input stamp.

## RootLoopEvent

`sender()` is the form. **Raised on `AppContext::events()`** each time a form takes the root loop
and becomes the main window - before its first layout, and before it shows.

**Put what belongs to the main window on it here.** The application's notices come this way.

## FormBase::topLayer

**A control over the root, inside the window**, laid out after the root in the same box. A form
owns at most one, and setTopLayer replaces it.

- It is a root of its own, built with a CreateParams over the form.
- It has no say in the window's size.
- It is painted after the root and meets the pointer first. A point where it meets only itself goes
  on to the root.
- Tab reaches it after the root's last stop - see FocusNavigator.
- The focus goes back to the root when the control holding it in the layer is hidden: to the
  control in the root it came from, or where showing the form puts it when that control is gone.
  Where neither takes it, it goes as from any hidden control - see Control setVisible.
- A control in it that should leave the focus alone on a mouse press says MouseFocus::Keep, and
  NavigationReach::No where the keys should not reach it either.

## FormClosingEvent

`sender()` is the form. Raised by the window's close button, the system, or a mouse click on the
form behind a popup.

**A handler settles unfinished work here**, or calls `refuse()` to keep the window up. The request
that asked then does nothing else.

- `requestClose()` asks, then closes. The close button and the platform's close request call it.
- `close()` never asks, so Escape always works.
- A form with an answer of its own overrides `readyToClose`, as an in-place editor does.
- The owner calls `dismissOnOutsideClick()` when the user clicks outside a popup or changes
  windows. Override it to return false while the popup should stay open. The close button
  and Escape still work.

## FormPaintedEvent

`sender()` is the form. **Raised on `AppContext::events()`**, which outlives every form, so a
watcher follows paints from window to window.

**Raised only while something is connected** - a form nobody watches reads no clock.

## FormFullscreenChangeEvent

`sender()` is the form. **Raised when its window has entered or left fullscreen**, with
`isFullscreen()` already answering the state the window is in.

**Follow the event, not the request.** A compositor may refuse a request, and may put the window
fullscreen itself. A form that shows and hides its bars in a handler is right in every case.

**The handler runs before the first frame in the new state**, so what it hides or shows is in
that frame.

## FormBase setFullscreen

**Asks the window for its whole screen, or for the placement it left** - see IPlatformWindow
setFullscreen for what each platform answers. A fullscreen window wears no frame: its root has
no margins, corners or border - see WindowFrame.

**What stands on the screen is the form's own.** A title bar stays unless the form hides it. The
MillScene showcase hides its title bar on FormFullscreenChangeEvent, and leaves fullscreen on the
key that entered it, on Escape, on a double click its scene does not take, and on the command
the scene's context menu holds while fullscreen.

## FormBase setKeepsScreenOn

**The screen stays on while the form's window has the focus.** No screensaver starts, and the
display is not dimmed or turned off for want of input - see IPlatformWindow setScreenHeldOn for
what each platform holds. The form takes the hold when its window takes the focus and lets it go
when the focus leaves, so a window standing behind another application holds nothing.

**Stated once, at any time.** A form that sets it in its constructor holds from the first focus,
as the MillScene showcase does.

- A menu or a tooltip of the form takes no window focus, and the hold stands under it.
- A dialog the form opens takes the focus, and the hold is let go until the focus is back.

## FormBase setUserResizable

**A form the user may frame.** It opens its size range while `AutoFit::Yes` still places the window
around its content, so the platform has an edge to offer before the user asks for one. The first
move or size of the window stops the fit and keeps both the size and the place: the form stops
following the control it was placed on.

**The range is the content's own floor and ceiling** - `composedMinSize` and `maxSize`. A form
that states a floor of its own keeps it.

**A popup is held through its own frame gesture.** On Win32 the system's move or size loop takes the
focus and gives it back, and a focus change is normally read as the user going elsewhere; on
Wayland the client moves and sizes the popup itself. The form the popup stands on holds it from
`wnd_userFrameStarted` to `wnd_userFrameEnded`; a form holding a whole stack finds the hold before
it walks down and closes what stands on it, so a message box raised from the app menu's Settings
page is held too.

**Called from the form's own constructor**, before the window is shown. A message box is the case
it was added for.

## FormControlBase

**The root's style decides how the window looks** - its frame, its radius and the shadow it casts
are the sizes the style resolves to, and its surface the style's rules. The window's role decides
none of them, and a root that wears no style has none.

## Control

**Create controls through the `add-` and `create-` methods** of the parent control or the form,
rather than through a constructor.

**An event costs a control no storage until it is connected.**

`bindEnabled` reads the enabled flag from a predicate. During construction use
`Control::enabledWhen`. Pass `StatePropagation::Stop` to skip later state listeners on the control.
The selection and other state flags stay as they were.

## Control animate

**Runs on the application's controller**, reached through the form. `animator()` returns it, or
null while the control is in no form.

**A control in no form takes the end value at once** - nobody sees it. A header built expanded, or
a grid cell selected before the grid shows, takes this route.

stopAnimation and stopAnimations take the same route. GridDescriptor::animateCell does the same for
a cell.

## Control setFocus

**The focus lands on this control**, or on its current item where it keeps one. A container above
that keeps a current item makes the control that item, as setCurrentItem does: a pick with no
modifiers, so a multi-select view's selection becomes the control alone. Focus arriving at the item
already current leaves the selection as it is.

**The call reads nothing of the user's input.** The keys held and the device that acted last play
no part. A container takes the control as a key with no modifier held would bring the focus to it.

**The control asks its parents to reveal it.** A page control selects the page and an
expander opens its body. If you hid the control or an ancestor, the request stops before
opening any container.

The form must be visible. The control must be enabled and accept focus through
`NavigationReach::Yes` or `MouseFocus::Self`. If it cannot take focus, `setFocus()`
throws `std::logic_error`. To select the initial item before showing a window, call
`makeCurrentItem()`.

## Control trySetFocus

**The same reveal and focus rules apply as for `setFocus()`.** The call returns false
if the control cannot take focus. Pass `ScrollIntoView::Yes` to scroll on success.
Scrolling waits for layout if the control has just been revealed. The default leaves
scrolling to the caller.

## Control visible

**The caller sets visibility.** `visible()` reports the setting made with `setVisible()`,
`show()`, `hide()` or `toggleVisible()`. Switching pages and folding sections preserve it.

## Control shown

**The parent also decides what participates in layout.** An inactive page or the body
of a folded section returns false from `shown()`. Opening a section keeps a body you
hid out of the layout. A required part, such as the dropdown strip of an editable
combo box, stays shown.

A container can call `suppressChild(child, true)` to leave the child out of layout,
painting and navigation. Pass false to use the child's own visibility again.
`adjustChildVisibility(child, true)` keeps a required part shown. Pass `std::nullopt`
to remove the override. `shownChanged()` runs when the local result changes.

## Control shownInTree

**Start at the control itself.** `shownInTree()` checks `shown()` up to the root.
Pass an ancestor to stop before it. A child of a folded body can return true from
`shown()` and false from `shownInTree()`. A walk from the root can test just
`shown()` at each step. The form has its own visibility setting.

## Control directChildContaining

`container.directChildContaining(hit)` returns the immediate child containing the hit.
The result is null for the container itself, an outside control or a null hit.
`Control::isNotNullAndShown(child)` checks the pointer and the child's `shown()` state.

## Control findAncestor

**The container limits the search.** The predicate sees the supplied control and then each
parent up to the container, excluding the container itself. A control outside this subtree
gives `nullptr` without calling the predicate.

## Control setVisible

**A hidden control holds no focus.** Hiding the control that holds the focus, or anything it
stands in, hands the focus to the nearest control over the hidden one that can take it, and to
nobody where none can - the next key then starts at the form's root. A control in the top layer
hands it back first - see FormBase::topLayer. Showing the control again gives it no focus.

**A popup standing on a hidden control closes**, as one standing on a deleted control does.

## Control setFocusByKey

**For a control's own key handling.** The focus is moved by that key and carries its modifiers, so
a stack reads Shift and Ctrl as it reads them on an arrow the navigator answers - a range, or the
current item moved alone. The handler names a stop, and the call takes it unchecked.

## Control setFocusByPress

**The mouse press's own.** The framework calls it with the control the press is on, and the focus
goes where MouseFocus sends it - see MouseFocus. A stack reads the press's modifiers, and a grid
row the cell the press landed on.

## Control makeCurrentItem

**The nearest container above that keeps a current item answers**, whether or not it takes the
control - see Control takeCurrentItem. The focus stays where it is; a focus scope holding the focus
shows the new item through its focusDelegate.

**Where no focus scope stands above, the window's root takes the control** as the item its window
opens on - see ContainerBase takeCurrentItem. A dialog opens on another answer this way, and a list
on the line the path went through.

A stack scrolls the item into view on the next layout. When restoring a saved position, call
`makeCurrentItem(ScrollIntoView::No)`. The stack still makes the selection and reports the
change. The same option is available on `setCurrentItem`.

## Control takeCurrentItem

Asked up the chain by makeCurrentItem. A focus scope answers yes, and takes the control where it
can be an item of that scope - see StackBase. A window's root answers yes for what nothing below it
took - see ContainerBase takeCurrentItem. Every other control answers no, and the question goes on
up.

## Control nestedCurrentItemChange

**Told to what the item left.** When a container's current item moves, every control from the item
that was current up to the first one still holding the new item hears it, the item itself first. A
grid standing in a container drops its selected cell on it - see Grid.

## Control multiSelectionState

**Ask the item about its membership in the multi-selection.** The control calls
`multiSelectionStateFor(*this)` on the nearest enclosing focus scope. If there is no
enclosing scope, the result is `MultiSelectionState::NotApplicable`.

## Control multiSelectionStateFor

A focus scope overrides this method to report an item's selection state. The default is
`MultiSelectionState::NotApplicable`. StackView checks its selection and calls
`canSelectItem` for an item outside the selection. See MultiSelectionState.

## Control inputContextChanged

**Told just before the control re-reads its state** for something Hot and Current carry beyond the
control itself: the device switching, its window taking or losing the focus, or the Always show
focus setting. It reaches the hovered and the focused control and every control they stand in -
see VisualStateIndex.

**The re-read walks up and never reaches a control's parts.** A control that states a part's Hot
or Current through adjustNestedControlVisualState re-reads that part here. A slider does so for
its thumb, which reads hot in edit mode while the keys drive it.

## Control styleMetricsChanged

**Told to every control of every form when the styles' sizes switch**, before the form lays
itself out again - see StyleMetricsSwitchEvent. RichControl takes its style's new sizes here. A
control that works a size of its own out of a style states it again here.

## RichControl style

**The control stores one style index.** Supply an ElementId or ElementIndex to the constructor
or to setStyle. A constructor uses the last ElementIndex supplied, then the last ElementId
if no index was supplied. An OptionalElementIndex sets the default when both are absent.
`style()` returns the stored OptionalElementIndex. The control uses the style's rules for
painting and its sizes for layout. Sizes set on the control override the style and persist
across theme changes.

**A ControlMetrics given whole states every size**, so a switch leaves the control as it is.

**A size worked out from a style and then stated is the caller's.** A Padding built from
`styleMetrics(indices().button).padding` stays what it was when it was built.

**The style goes in ahead of the sizes.** RichControl binds the style first and each single size
after it, whatever order the properties arrive in, so a MinSize overrides the style's minimum.

## Control reveal

**The control opens its enclosing containers from the host down.** Each parent can
implement `revealChild` to select a page or open a folded section. The call returns
true if it revealed anything. It leaves the host and the caller's visibility settings
unchanged. A search uses this to show a match. A page can use it to show a row named
in a URL.

## LayoutPass

The form owns it, and a control reaches it through its AlignEvent.

**It holds one question**: whether everything laid out so far is at a size this pass measured it
against. A control laid out at a size the measure never saw says so through
`AlignEvent::invalidatePass`, and the form walks the tree again before the frame goes out.

**Only an align event can ask.** Outside a pass, call `FormBase::invalidateAlign`. Inside one, that
call is dropped.

**An invalid pass still lays everything out.** The next pass reads what this one wrote - remembered
wrap widths, body viewports, scroll ranges - so a control may not return early on `valid()`.

## invalidatePass

**It only asks.** The walk carries on, and the tree is walked again before the frame goes out.

**What it asks on must converge.** The next pass must hand back the same number, or the form lays
itself out again on every frame. A width in design units converges in one step.

## Remembered text width

**A wrapping text is measured at the width the last align broke it at**, rather than at the
control's maximum, which has no width unless a MaxSize gives one. Otherwise a two-line text would
measure as one line, and a panel's bar would lose a line.

- A changed width asks for one more pass, which hands back the same width.
- It is kept in design units, only while `isWidthGivenFromOutside()`. A form measuring for a
  placement ignores it, and an empty text keeps none - see Stack.
- It is the content's width. A control drawing its text in a narrower box takes the difference off
  in `measureText` - see ButtonBase.
- PanelBase remembers the body slot its text is in instead.

## Control::contentAroundText

**Adds what a control sets beside or over its text** - an icon, a mark. The default returns the
text alone.

**Both passes call it**: `calculateContent` with the text measured at the remembered width, and
`alignContent` with a wrapping text measured again in the granted box. So a control laid out at its
measured width keeps it. An empty measurement is not passed, and the granted box is kept.

An override of `calculateContent` that skips the base adds these itself. The align pass still calls
this.

## TraversalOrder

**Lets the viewport range be found by a binary search.** Set `x` or `y` for children sorted along
that axis, never both.

`laneExtent` is zero for a single lane. A wrapping container states its widest lane, since items in
one lane end at different offsets.

## ClickEvent

**Raised once, on the control the click is on.** A key's press is on the focused control. A mouse
click is on the control under the pointer, or on the nearest control above it that answers
ClickTarget::Self - see ClickTarget. A mouse click on a label inside a tile is a click on the
tile.

**NestedClickEvent follows it**, from the same control up to the root. A handler that stops the
ClickEvent spends the whole click, and no NestedClickEvent is raised.

**A handler that deletes its control stops the event**, or the walk that follows reaches the deleted
control.

## NestedClickEventBase

**What NestedClickEvent, NestedDoubleClickEvent and NestedTripleClickEvent carry** besides the
click itself:

- `control` is the control raising the event, whose handlers run.
- `clickedControl` is the control the click is on, the same at every step.

## NestedClickEvent

**Raised on the control the click is on, then on each parent in turn**, after ClickEvent.
OnNestedClick hears a click on its own control and on every control inside it.

**Any control on the way may stop it**, and the controls above hear nothing. A stack picks its
current item from it - the item `clickedControl` stands in - so stopping it below a stack keeps
that stack's current item where it was.

## Control isInteractive

**Any one of four answers makes a control interactive**: ClickTarget::Self, NavigationReach::Yes,
MouseFocus::Self or FocusScope::Yes. MouseFocus::Keep alone leaves the press to the parent, and
does not count.

**Only an interactive control lights up hot and pressed**, and only one lends its look to a child
painted inside it. A label or a plain container has no state of its own.

An action requires an interactive presenter. If `isInteractive()` returns false, the first
state query reports a logic error before the control's first paint.

## DoubleClickEvent

**Raised the way ClickEvent is**, on the control the click is on, and NestedDoubleClickEvent
follows it up from there.

**A double click is also a press.** The form reads it as one unless a handler stopped either event,
so a control that acts on a double click stops it.

## TripleClickEvent

**Raised the way DoubleClickEvent is**, and read as a press on the same terms.

**The platform window counts the run**, since Windows reports every press after a double click as
a plain press. A third press nobody handles arrives as that plain press, so ignoring this event
loses nothing.

## AdjustContextPopupEvent

**A handler adjusts the built-in menu here**, through `actions`. To replace the menu outright, stop
ContextPopupEvent, which comes first. Its control is what the menu stands on - a text box, a tree's
row.

## DestroyEvent

**A handler gets the control's identity and nothing else** - the derived parts are already gone.
Use it to drop a pointer to the control, as an Action does for each presenter.

## AdjustChildInsetEvent

**The inset the children sit at**, not a child's padding. It starts as the content padding, which
keeps text, icons and children together.

## InvalidateEvent

`None` and `InputController` are the invalidation alone. `HoverEnter` and `HoverLeave` also tell
each control the hover entered or left it, and `FocusEnter` and `FocusLeave` that the focus did.
`PressDown` and `PressUp` invalidate only a control that responds to the pointer.

## PopupOpeningEvent

**A click can open a popup only if the container allows it.** `canOpenPopup` and
`canOpenPopupImplicitly` send this event through `nestedControlOpeningPopup`, starting
at the clicked control and continuing up to the root. Any control on the path can call
`stopPropagation()` to refuse the popup. The query then returns false and the click
can continue to the parent.

A grid row checks `implicit` when the click selects a cell. It allows a click on the
dropdown arrow to open the list, but a click on the main face only selects the cell.
A click that modifies the row selection blocks both kinds of popup. See RowContainer.

## Control canOpenPopup

Call `canOpenPopup(event)` when opening a popup is the only purpose of the clicked part,
such as a dropdown arrow. It sends a `PopupOpeningEvent` with `implicit` set to false.

## Control canOpenPopupImplicitly

Call `canOpenPopupImplicitly(event)` when a click on the control can also select it.
For example, the main face of a combo box can open its list, and a caption can open
its in-place editor. The query sends a `PopupOpeningEvent` with `implicit` set to true.

## DropdownPlacement

**The anchor is a control or a rectangle in its form.** FormBase::placeUnder uses the lower left
corner by default. Set placement to choose another edge. State clearance and minWidth in design
units. A popup takes the greater of minWidth and the anchor width unless matchAnchorWidth is
false. Each call sets both the gap and the width, including when a popup opens again.

## Popup owner

**A part of another control's face answers that control** - a dropdown strip answers the control it
drops for. Any other control answers itself.

The popup's target, `FormBase::popupTarget`, is the owner whichever part opened it. So:

- a second press on any part of the owner closes the popup and does nothing else - a split
  button's face runs no command while its list is up;
- the whole control looks dropped down, and a popup placed by its target falls from the whole
  control;
- the popup closes when the owner is hidden or deleted, and stays up when only the strip is hidden.

## GetActionStateEvent

**The first control to claim the action is its subject**, and ActionClickEvent reaches it. Asked
upwards from each of these, then of the action itself:

- the in-place editor for a button with `MouseFocus::Keep`;
- the presenter asking;
- the focused control in this form, or the item being edited while the editor holds the focus;
- the control a popup form was opened on;
- the form's current item.

With no claim, the action is enabled while it has an OnClick handler or a list of commands.

## Action

**An action serves controls and owns none.** It serves several at once, and runs with no control at
all - a shortcut still runs it while the button sharing it is scrolled away and destroyed.

**Its state is asked for, never kept.** Enabled and selected belong to whatever the action acts on.
Call invalidateState() when the answer changes.

A button with `MouseFocus::Keep` gives the in-place editor the first claim on its action. The
editor keeps that claim even when it disables the action. With no text selected, Delete stays
disabled even if the list could delete the item.

When a control outside the editor claims the action, the editor first offers the pending text.
A refusal cancels the command. After acceptance the action checks its state again and focuses
the subject if it can take focus, then delivers the click.

**Pass an action to the control's constructor or call `action.attach(control)`.** The
control handles clicks the same way in both cases. Call `action.detach(control)` to
disconnect it.

## Action presenter words

**The control keeps its own text.** If the control has no text when it attaches, the action
supplies the caption, updates it on `invalidateText()` and clears it on detach. A control
given an action in its constructor binds its own text before it attaches.

**The control decides how to handle a click.** By default, `RichControl::invokeActionOnClick`
invokes the action with the control as its presenter. A `SubmenuOpener` opens its submenu
without invoking the parent action. A split button handles its dropdown strip's click
and the dropdown keys through the same command.

**Use `setItems` to supply child commands.** A null entry separates groups. The menu
creates a `SubmenuOpener` for the parent action.

## keepsInPlaceEditForAction

For a presenter with `MouseFocus::Keep`, this method determines whether an outside
press leaves the editor open for the command. An attached toolbar button keeps the
editor open until the click. A `MenuItem` allows the popup to close on press. A press
on a split button's strip follows the focus policy of the whole button.

## Action adjustTooltip

**A button supplies the command name and shortcut.** A menu line displays both in the menu itself.

**The presenter's body takes precedence over the action's TooltipText.** If both are empty, the
action receives the presenter's AdjustTooltipEvent. It can supply a body in `event.text` or a
caption alone in `event.header.caption`. Call invalidateState() when the answer changes to refresh
a visible tooltip.

## Shortcut

**An empty shortcut matches no key** and adds nothing to a tooltip's caption.

**An action holds any number, and each one runs it.** A menu line and a tooltip's caption show the
first.

- Each `Shortcut` property adds one, in the order stated.
- `addShortcut` adds one after those.
- `setShortcut` makes its key the only one, so `setShortcut({})` leaves none.

## ActionEventBase

**Either side answers**: a control claiming the action as its subject, or the action itself, with
`control` null.

## ActionClickEvent

**Reaches the control that claimed the action**, or the action itself when none did.

## Actions

**Each form holds one, and AppActions is the application's.** A key goes to the focused control,
then the form's actions, then AppActions.

**A shortcut belongs to a scope, not a control**, so it works while its button is scrolled away or
its menu is closed.

## ClipMode::None

**Visits every control in the subtree**, in view or not, in the order its containers hold them. For
a walk in document order rather than over what is on screen.

## Tooltip

**The framework drives it**, asking a control for its tooltip through nestedAdjustTooltip. A control
that must show its tooltip at once calls `form().tooltip().showRightNow(control)`.

Call `Tooltip::captureDragPreview(source, press)` once when the drag starts. Pass the original
press in form coordinates. The result holds the visible part of the source as `image` and the
press relative to that image as `hotspot`. If the source lies outside the drawing surface or
the canvas has no backend, the image is empty.

At the start of a drag, `showDragPreview(control, std::move(bitmap), hotspot)` places the snapshot
and the control's action tooltip in one click-through window. The hotspot is the press position in
bitmap pixels. Call `showRightNow(control)` as the pointer moves and `stopAndHide()` when the drag
ends. An empty bitmap shows the action tooltip alone.

**A tooltip is a caption and a body.** The caption line holds the control's name and the key that
runs it, in bold; the body is what the control or its action states. Either part stands on its own,
and with neither there is no tooltip.

**The control supplies the tooltip header.**

- A button, including a `MenuCommand` on the command bar, shows its caption and the
  shortcut from `GetShortcutEvent`. A handler can supply a caption for a tooltip without
  a body. The button appends the shortcut.
- `MenuItem` and `SubmenuOpener` show the command name and shortcut in the menu. Their
  tooltips contain only what the handler or action supplies.

**A clipped field appears in full only once.** A control supplies the clipped text through
`overTextAnswer`. The framework displays it over the original field unless the rich tooltip
for that control already shows the full text in its caption or body. Formatting can differ.
A partial match or text beyond the tooltip's line limit leaves the overflow hint available.

The framework checks again when the tooltip changes. A delayed tooltip that includes the
full text dismisses the overflow hint. If the tooltip stops showing the text while the
pointer remains over the clipped field, the overflow hint can return.

**A control inside a scroll box answers nothing.** Its text is reached by scrolling rather than
withheld, and one row cut against the body's width would be answered with the whole of the text the
body holds.

**What a tooltip is about follows the controller:**

- While the mouse drives, the control under the pointer. A hover move hides the tooltip and starts
  the wait for the next.
- While the keyboard alone drives, the item the focus is on - a container holds the focus for its
  current item. The focus moving to another item does the same.
- When the mouse takes over, the hover counts at once, unless the pointer is on the focused item.

**A tooltip stays up while it is still the answer.** Moving onto a child with no tooltip of its own
keeps the tooltip of the control the child is in. One tooltip is in play at a time, in the form of
the control pointed at.

**A tooltip link takes input over its visible text.** Each wrapped part has its own hit rectangle.
The rest of the window passes clicks through. Hovering anywhere over a linked tooltip keeps it
visible, including over plain text and padding. On Wayland the pointer over a transparent area is
known where the compositor reports it to the tooltip's owner or an ancestor. A link click
dispatches from the source window.

**A tooltip is placed where its control comes to rest.** For a control still gliding, the tooltip
goes where the glide ends and waits there. Later it moves with the control when the form is laid out
again, as a popup does. A control scrolled out of view leaves the tooltip where it is.

**Its size:**

- Lines break at k_lineWidth, 480 design units, and the window is as wide as the widest line.
- A caption and a body stand k_partSpacing apart, 6 design units.
- A tooltip over text repeats the lines the control broke, at the width the control broke them.
- AdjustTooltipEvent::maxLines limits the height to 20 lines by default (Tooltip::k_maxLines).
  A preview uses six (Tooltip::k_previewLines).

## OverTextAnswer

**What a control withholds under the pointer**: the words it cut, the box they were broken in, the
look they were broken over, and how the window lays them out.

- `text` - the control's own adjusted text, or a cell's.
- `anchorRect` - where the first glyph stands, in the form's coordinates.
- `format`, `textAnchor`, `wordWrap` - what the words were laid out over.

`setAnchor(bounds, drawn, anchor)` places the rectangle at the text's anchored origin. Pass
the original text bounds and the measured text size. The rectangle keeps the width used
for wrapping and the height of the drawn text.

## Control overTextAnswer

**A control answers with its own cut text** where three things hold: the text was trimmed in the
last paint, the pointer stands on it, and the control is not on a scroll box. The words are set in
the format the control states, and the rect is the box they were drawn in, moved by whatever anchor
placed them.

**A control that draws something other than its own text answers for what it draws.** A grid row
answers for the cell under the pointer - see RowBase.

## Control invalidateTooltip

**A tooltip keeps the words it was shown with.** A control that changes its tooltip's words while
the tooltip may be up calls this - a tooltip spelling out what the typed text means does.

The framework asks the control again if its tooltip is visible. It also asks again if the
delay expired with no text and the same control is still under the pointer or keyboard focus.
This lets a result from a worker arrive after the initial request. An active delay continues
to run, and a dismissed tooltip stays closed.

When clipped text becomes available under a stationary pointer, call `invalidateTooltip()`
on the hovered control. The framework asks for its overflow text again, even if the earlier
request returned none. Reserve `hoveredZoneChanged()` for a change of field under the pointer.

## AdjustTooltipEvent placeDragHint

Call `event.placeDragHint(point)` with a point in form coordinates. The hint uses mouse
placement by default and stays open during input. Pass a second argument to choose a
different placement. The drag owner closes the hint when the drag ends.

## AdjustTooltipEvent::writePreview

**For a tooltip previewing a longer text**, such as the paragraph an anchor link leads to. The
preview goes after what the tooltip holds.

**The preview sets maxLines to six.** The text stays whole. The tooltip measures the height
of the first six lines after wrapping at the available width. Following lines and paragraphs
continue on the last visible line at reduced opacity. Text running past the right edge fades.

An indent or alignment the preview states holds after it, so a line added after a preview states
its own.

## FocusNavigator

**It takes the keys no control on the focus path took**, after the form's shortcuts and the
application's: Return and Space, Tab, the arrows, Home, End and the page keys.

**The nearest focus scope bounds the keys.** Tab steps out of it as a whole, the arrows and the
page keys move inside it, and Home and End go to its first and last stop - see FocusScope.

- **An arrow** asks the focused item's parent for the child the step lands in - see
  Control navigationNeighbor. A parent with none hands the step to its own parent, up to the
  scope. The child named is entered down to a stop - see Control navigationEntry.
- **Tab** reads the order the containers keep their children in: the collection, or
  Control::navigationSlots where a container keeps one. Shift+Tab walks the same order back. Past
  the root's last stop the walk goes on into the top layer, and past the layer's last stop it
  comes round to the root's first - see FormBase::topLayer.
- **A page press** is as many arrow steps as fit in the view, along the axis the view scrolls
  on, the item it starts from counted. The view is the one the scope or a box inside it scrolls
  the item in - a Menu's list - and the scope's own otherwise. Where nothing overflows, it goes
  to the end.

**Entering a focus scope lands on its current item**, whichever way the focus comes in.

## FocusNavigator enterShown

**Moves the focus into a control the way showing it enters it.** A container is entered at its
current item, and at its first stop in reading order where that holds none, each level by the same
rule - see ContainerBase currentItem. A focus scope whose item moves with the focus is entered as
a step from outside enters it, and a focus scope holding no other stop takes the focus itself.
The stop is scrolled into view, and the navigation line is dropped, so the next arrow starts a run
from there.

**Answers the stop**, or nothing where the control is hidden, disabled or holds no stop - the focus
then stays where it was. The form's root is never landed on.

A form's window coming up enters its root this way, and so does a page control turning pages.

## NavigationStep

**The line is what makes the way back the way forward.** A run of steps one way keeps one
coordinate: a vertical run keeps x, a horizontal run keeps y. Each step writes the other
coordinate into the stop it landed on, at the edge it crossed. Down from a button and Up again
come back to that button, however wide the item between them.

**Any other move of the focus starts a new run**, from the middle of the item it lands on.

Use `step.lineInContent(container)` to compare the line with the children's layout positions.
It subtracts the container's content origin, including its child inset.

## Control holdsNavigationStop

**Shown, enabled, and able to take the focus or holding a child that holds a stop**, read in the
order navigation reads the children in. Every child a container's navigation answers with holds
one.

## Control navigationNeighbor

**`child` is the child the focus is in, and the answer is another child**, holding a stop. Null
hands the step to the parent. The default answers null: a control has to say how its children
are placed before a step moves among them.

- StackPanelBase - along the lanes, the next item in the order. Across them, the item of the next
  lane nearest the line - see Stack.
- PanelBase - up and down from row to row, sideways along the middle row - see PanelBase.
- GridBase - null for an arrow, which the grid has walked over its field already. The steps of a
  page press walk the rows.
- TreeNode - Right from the header of an open node goes to its rows.
- RowExpander - Down from the header into its rows, Up from the rows back to the header.

## Control navigationEntry

**The answer is the child a step from outside lands in**, holding a stop. The default is the first
such child in reading order, whichever way the step comes.

- StackPanelBase - entered along the lanes, the near end of the lane nearest the line. Entered
  across them, the item of the near lane nearest the line.
- PanelBase - from above or below, the first row from that edge holding a stop. From a side, the
  row nearest the line, from that side.
- RowExpander - from above, its header; from below, its rows. From a side, the header while the
  line runs above the header's foot, the rows under it.


## Input

**One per application, not per form**, so every member is static. The focus leaves a control when it
arrives elsewhere, and that may be another window.

**Two controls name the focus.** `focusHolder()` is the holder - a container holds the focus for
its current item - and `focusDelegate()` is the control the focus is on: the holder's
Control::focusDelegate, which is the item. Both are the holder where it delegates to nothing.

**A state is on a path, not on one control.** The hover is on the hovered control and on everything
it stands in. The focus is on the delegate, on everything it stands in, and on through the popups
up - see Control isFocused - so a panel and the form's root are focused while the focus is inside
them. A move walks each side up to where the two paths meet, telling every control on the way and
animating its factor, and stops there: everything above answers the same before and after. Whether
a control shows the state is its own business.

**A control asks about itself through Control::isFocused(), isHovered() and isPressed()**, rather
than comparing pointers with these. A test for the delegate itself - the row a grid's keys apply to,
the item a press landed on - compares with `focusDelegate()`.

## Control isFocused

**The focus is on a path.** It starts at Input::focusDelegate and goes up through the parents. At
the root of a popup that is up, it goes on at what the control that held the focus when the popup
came up answers for - its focusDelegate - and up from there, through every popup of a stack. Where
none of the form's controls held it, the path goes on at the control the popup was opened on. A
dialog is a window of its own and no part of its owner's path.

**So a popup takes the focus and leaves the look.** The control the focus was on reads focused with
everything it stands in for as long as the focus is in the popup: a text box keeps its caret under
its own menu and under one a tool button dropped, and a row whose cell holds the open list keeps its
ring. A button that dropped a menu without taking the focus takes none of it, and reads selected
while the popup is up - see Control::isActivePopupTarget.

**A popup gives the focus back where it found it.** As it closes, the focus goes to the control
that held it when the popup came up, so a tool button pressed without taking the focus leaves it on
the work it was on. Where that control cannot take it back, the control the popup was opened on
takes it.

**Only a control whose answer changed is told** - see Control::focusChanged. Opening a popup and
closing it leave the chain it was opened on quiet.

**Keys stop at a popup's root.** A key the popup leaves never reaches the control it was opened on.

**A focus scope wears the ring as a fallback**, while the path starts at it or comes into it from a
popup opened on it, with no item of its own below it. Otherwise the item wears the ring and the
scope reads focused without one; a list with nothing in it wears its own.

## InputController

**What the user does switches the two:**

- A pointer move, press or release turns the mouse on and the keyboard off.
- A key turns the keyboard on and the mouse off. A held key's repeats switch nothing.
- A bare modifier turns the keyboard on and leaves the mouse as it is.

The first move after the pointer comes into a form only hit-tests - see FormBase::wnd_mouseMove.

**`!Input::mouse().active()` tells whether a key did this.** A mouse click always finds the mouse
on. A key other than a modifier finds it off, unless the pointer moved during the key's repeats.

**The hover is where the pointer is**, moved only by the form's hit-test. A control reached by a key
is hot through its focus and the keyboard instead - see VisualStateIndex.

**Paint reads the factors** through `RuleInput::Keyboard` and `RuleInput::Mouse`. A switch is one
crossfade, and each step repaints every window - see InputSwitchEvent. The hovered and the focused
control re-read their state as well, since their Hot and Current carry the device - the focused
one all along the focus path - see Control isFocused.

## ContextMessage

**Says something once, about what the user did** - why a typed value was refused, that a file
was written. Pass the control to show the message below it. Pass the form's content to center
a message about the whole window over that window.

**It lasts as long as that window.** Moving the pointer to another control, or any user action,
hides and forgets it, with no timer. A second message replaces the first.

**Use nestedAdjustTooltip for a message that stays available on hover.** TextBox does this
for a refused value.

## GetShortcutEvent

**The attached action answers**, or an empty shortcut comes back. A control holds no pointer to its
action, so a menu item asks.

Use `onGetShortcut(reportShortcut(key))` for a fixed hint. The callback keeps a copy of the
shortcut and supplies it for display. Register the key handler separately. An action presenter
asks its action for the current key each time.

## AppActions

**The commands that belong to the application** rather than to one form. A key is looked up here
last. StdActions::registerAll puts the framework's own commands here.

## appMenuAction

**Every AppButton presents it from its constructor.** ApplicationBase::initialize connects its click
to the application menu, through connectAppMenu.

## TraversalMode

- `Manual` - the visitor calls `context.traverseChildren()` itself, from inside the visit. Use it
  when the visitor keeps data on the stack for the children's contexts.
- `Auto` - ControlTreeWalker calls `traverseChildren()`, and each child's visit runs in its own
  stack frame.


## FormBase::configName

**The name of a section in the application's Forms schema** - `MainForm` for the main form. A form
with no name stores and restores nothing.

**Set it before show().** The first placement hands the stored placement to the window, and on
Wayland it is the last moment the toplevel can be named to its session.

**The placement is stored on every hide**, and a close hides first - Alt+F4 and the compositor's
close included.

## FormBase::windowFocusedFactor

**The form animates it** on `AnimationSlots::WindowFocused` whenever its window takes or loses the
focus. A form not painted yet takes the value at once.

**A popup reads the window it opens over.** A Menu or Tooltip window never takes the focus, so a
popup returns its owner's factor, up to the first Dialog. A Dialog returns its own, owned or not. A
Wayland layer-shell Dialog, placed `ScreenRight`, gets no activated state and reads 0.

**A window stays focused while the application is working in it**, even when the keyboard focus
moved to a no-activate popup of it - a menu or a message box. The ring and the focused looks stay
on. A real activation of another window, or of a dialog of its own, turns them off.

What reads it:

- The color chain, through `AdjustPaintEvent::setWindowSelectedAmount` - how much of the selected
  factor is the window's focus. `DialogTitle` states 1, so its `Selected` rules follow its window.
- `RuleInput::WindowFocused`, alone or joined to another input in a rule's `andInputs`. `Focused`
  is the control's own focus alone. The band's focus rule reads "when focused and window focused",
  so a selection in an unfocused window shows only the band's resting rules.
- The focused control's `VisualStateIndex::Hot`, which the window's focus is part of, so the
  ring is in the accent only while its window has the focus and in the strongest ink otherwise.
  The form re-reads that control's state as the focus changes.
- `TextBox`'s caret, drawn only while the factor is 1.

`FormFocusChangeEvent` marks the moment of each change. Paint reads the factor.

## PaintEvent windowFocusedFactor

**A control reads the factor here while it paints**, with no subscription. Each step of the
animation repaints the whole window, since the form cannot know which controls read it.

**The root's paint takes the form's factor, and every other control takes its parent's.** A
control that states one of its own hands it to everything inside it - see
AdjustPaintEvent::setWindowFocusedFactor.

## Control childSurfaceBounds

**A container states where a child's surface and frame stand**, in the coordinates the child's own
topLeft is measured in. A child it states nothing for stands them on its bounds.

The stated rect is seen through the container's view. The child's content is still clipped to the
child's viewport, so the surface and the frame may reach where the content never does. The paint
walk enters the child for that rect as well, and an invalidation of the child repaints it.

ScrollBox states one for its body: the slot together with the bars beside it and below it. A top
bar stands outside it.

## PaintEvent surfaceBounds

**The rect the surface and the frame are painted on** - the control's bounds, or what its parent
states for it in Control::childSurfaceBounds. A scroll box's body paints on the slot and the bars:
its frame runs round all of them, and its surface fills the column the bars stand in.

**An edge a paintSurface or paintFrame override draws goes on this rect** - a band, an indicator -
together with `cornerRadii()`, which are worked out on it. What the control lays out inside itself
stays on `controlBounds()`, which the scroll carries.

**A scrolled body's frame is painted last.** Its content passes under the slot's edges, the fades
the box draws along them come next, and the box paints its bars in the frame's turn, just before
it - see ScrollBox. A bar stands on the body's surface and turns the frame's corners where it
reaches one.

## AdjustPaintEvent setWindowFocusedFactor

**A mockup of a window states the focus that window holds**, so it paints focused or not whatever
the focus of the window it stands in. Everything inside it takes the same factor.

What follows it is what reads the factor off the paint: the color chain and
`RuleInput::WindowFocused`, the keys' share of a grid cell's hot state, and TextBox's caret. A
shadow drawn for the mockup follows it when it is designed at the same factor - see
FormBase::shadowDesign.

## AdjustPaintEvent replaceRing

**The ring is drawn at the control's current less the amount.** The stroke's Current rules, the
border's thickening toward ThemeMetrics::FocusedBorder and the frame's hold out of the grow-in all
read that. A rule reading Current on the surface or the ink reads the whole current.

**Time the amount as AnimationSlots::Current is timed**, as WithEditMode does with
AnimationSlots::EditMode. A control losing its indicator and the focus at once then has both fall
at one pace, and no ring shows between them.

## FormBase::shadowDesign

**Scaled to the form, and colored as the rule set colors a window's shadow** at the focus it is
given.

The window's own shadow uses its root's rule set and its window's focus, and is cast around the
border drawn around the root. A control over the content passes its own rule set and the factor it
paints at - the notices layer passes Tooltip, so a card casts a tooltip window's shadow. A mockup
of a window passes the factor it states for that window.

## FormBase::shadowPainter

**The form keeps the last four designs baked**, so the controls of one window share bakes. A painter
holds until four other designs are asked for, so ask for it where you draw rather than keeping it.

The window's own shadow has a separate painter.

## EditPhase

**A hold is one step, made as it ends.** A `Held` change shows the value and records nothing. A drag
ends on the release, and an edit mode's arrows end as the mode is accepted; either raises one
`Settled` change for the whole hold. A hold that ends where it began - a drag called off, arrows
taken back by Escape - makes no step. `SliderBase::editPhase` answers it for a slider.

## IEditHistory

**Fits any history** - deltas of a text, whole copies of a theme. A walk past the history's depth
does nothing.

`canUndo()` and `canRedo()` report whether the corresponding depth is nonzero.

**The owner applies a walk** and reports one change for it. It puts the caret or the selection where
the **oldest** step undone was made, or where the **newest** step redone was.

## GetEditHistoryEvent

**The control that claims Undo or Redo sets `history` to the history the command acts on.**
The tooltip puts the first step after the command name and before the shortcut. A HistoryButton
lists the steps from the same history in its dropdown.

**Each request uses the current editor.** Call `bindEditHistory(owner, provider)` with a
provider that returns its `IEditHistory*` or `nullptr` if there is no history.

A toolbar and its keyboard shortcuts use the focused editor's history, even if the page
also has one. A switchable text box yields both actions to its parent outside edit mode.

## StepHistory

**One list, split by a cursor** into steps in force and steps undone. A new step drops the undone
ones and becomes the newest.

- The newest step can be open to a run. The owner decides what joins it, and a walk either way
  closes it.
- The store grows from `firstSteps` to `maxSteps`, then each new step replaces the oldest. push
  returns the step it let go.

## StateHistory

**A StepHistory of whole copies**, for a subject small enough to copy per step and put back by one
sync. It also holds the state before the oldest step, where undo stops.

**A held edit makes no step**, and each settled one makes its own - see EditPhase.

Pass the name to `record(state, phase, stepName, place)`. Read the newest step's name with
`undoStepName(0)` and the next redo's name with `redoStepName(0)`. Check `canUndo()` or
`canRedo()` before reading the corresponding name.

## WithTextLayout

**Derive from it for a text that changes often** - a slider's value, a frame rate, the size of a
rectangle being dragged. Deriving is the whole declaration.

**TextEngine's cache is keyed by what a text says**, so a text rewritten every frame misses on every
paint and evicts the layouts the rest of the form draws from. A host here shapes its own text in
place.

**The words are written into the host's text, as any control's are** - a readout on its tick, a
count as it moves - and the stamp says when they moved. A gather that composes around them - a
parent's words, a ButtonBase end icon - is drawn from a copy the host keeps beside its text, so the
text stays what its owner wrote and the composition is made afresh at each gather. A text that
composes nothing is drawn in place, with no copy.

## WithTextLayout syncedLayout

Measurement, painting and hit testing use the same layout. When the control's text changes,
`syncedLayout()` calls `syncLayoutText()` before using the layout. The default implementation
supplies the entire text. `TextBox` can apply a pending edit instead.

## WithTextLayout positionedLayout

`const auto [layout, origin] = positionedLayout(context, bounds)` gives the control's
synchronized layout by reference and the point where it draws. Subtract the origin from
a pointer position before hit testing. Add it to a caret rectangle before drawing.
Pass the gathered text as a third argument to position that answer.

## Form

**Call the root's members on the form:** `form.createTopBar<DialogTitle>()` rather than
`form.content().createTopBar<DialogTitle>()`.

## SearchResult

**Keep one result per container.** Several results can use the same searcher. The container
holds a pointer to its result. Either object can be destroyed first.

**The search follows reading order.** It visits a control's own texts first, then its children
in order. A nested container with its own result handles its own matches.
See `Control::visitSearchTexts`.

**Search skips children the caller has hidden.** The parent can exclude other subtrees
by overriding `isChildSearchable`. The default returns true. A page control searches
only its current page. A scroll box excludes its scroll bars.

Matches inside a folded expander or grid section count before it opens. Moving to a
match reveals the enclosing sections.

**Call `Control::invalidateSearchMatches` when text changes without a new layout.** Layout requests
and caret moves already do this. The control calls `invalidateMatches` on the nearest result.
The result refreshes its matches on the next access. It also checks the searcher's revision
and receives `controlDeleted` when a control is destroyed.

**Read the total with `matchCount` and the zero-based index with `currentMatchIndex`.**
The index is empty when there is no current match.

**Use `currentMatchControl` and `currentMatchRangeIn` to locate the match.** The control
pointer is null when there is no current match. Pass the control and text part to
`currentMatchRangeIn` to get the range to highlight. The range is empty for every other text.

## SearchResult moveToMatch

**A step starts from the current match or the selection in its text.** If the text disappears,
the search uses the first selection in reading order. A caret on either end of a match counts
as inside it. Where two matches meet, the caret belongs to the second.

- FindTarget::AtOrAfterSelection includes a match starting at the selection start.
- FindTarget::Next looks for the first match starting after the selection start.
- FindTarget::Previous skips the match containing the selection and goes back one match.
  If no match contains the selection, it takes the last match before the selection start.

**Steps wrap at either end.** With no starting position, a forward step takes the first match
and a backward step takes the last. A step returns false when there are no matches.

**A step reveals the match.** It opens any collapsed parents from the outside in, then calls
`showSearchMatch`. A text box selects the match. A row selects the cell. Scrolling waits for
layout if the control has just opened or has yet to be laid out.

**Moving to another text calls `hideSearchMatch` on the previous one.** A text box collapses its
selection to the caret if the selection still covers the previous match.

## SearchResult moveToMatchFrom

**Start at the first searchable text in the control or its children.** The search takes the
first match at or after that text's selection start. If the text has no selection, the search
starts at its first character. A page opened at a member can start the search at that member.

## Control visitSearchTexts

**Call the visitor once for each text the control displays.** Pass the part number, text
and selection. The search uses the selection as its starting position.

- The control's own text is part 0.
- A row numbers its cells by the cell walk, and reads a cell holding a control with that control.
- A button showing its icon alone shows no text.
