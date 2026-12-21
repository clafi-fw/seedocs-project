# Context

The words that do not fit above a declaration.

## AppContext fileLink

`text << context.fileLink(path)` shows the path and opens it with the desktop's default handler.
Supply text or styled text after the path for a custom caption. The application remembers the
absolute target, so a later change of working directory leaves the link pointing to the same item.

## AppContext registerLinkHandler

**A scheme has one handler per application.** Register a scheme without its colon. Letter case
does not affect the registration. A duplicate, an invalid scheme, or an empty handler returns
false.

## AppContext openLink

**The handler receives the URL, the originating form, and the input stamp.** A call without a
form passes a null pointer. The result is true when the registered handler accepts the URL.
A path registered by `fileLink` opens through the desktop. Other scheme-less targets return false.

## PlaybackDisplayRateChangeEvent

**The playback display has a new refresh rate.** Read it with `AppContext::playbackDisplayRate`.
When the frame limit is automatic, `AppContext::playbackFrameRate` follows that rate.

## FrameMargins

WindowFrame holds two: the `margins` around the window, where the border and the shadow are drawn
and the pointer falls through past the border, and the `overhang` the system places past the
screen.

Use `margins.innerRect(outer)` and `margins.outerRect(inner)` to convert between pixel
rectangles with and without the frame. `margins.add(reach)` adds the inset on each side.

## PlacedWindow

**The size the window got, and no position** - a client is not always told where its window was
put. IPlatformWindow::standsAbove says which side of its anchor the window took.

## ThemeSwitchEvent

Raised on `AppContext::events()` when the application applies colors immediately or displays
a frame of a theme transition. `kind()` identifies which occurred.

## ThemeSwitchKind

- `AppliedImmediately` means the new colors took effect when the application called
  `AppContext::applyResolvedTheme()`. The window shows them at its next scheduled paint.
- `TransitionFrame` means a transition advanced. Visible windows paint the frame immediately.

## StyleMetricsSwitchEvent

Raised on `AppContext::events()` when a theme is taken whose styles resolve to other sizes than
the ones worn. The sizes land at once, with no crossing. Every form hands them to each control
wearing a style, puts its window frame and shadow in step, and lays itself out again - see
RichControl style.

## FormContext styleMetrics

**The control and the form use the same indices.** Pass `appContext.indices()` after the
platform when constructing a FormContext. Keep the application and its ControlIndices alive
while the form uses them. A control, its CreateParams, a form or a control event can read
`styleMetrics(indices().scrollButton)` for the scroll button's resolved sizes. See StyleMetrics.

## BackendSwitchEvent

Raised on `AppContext::events()`. It carries nothing: every window is on the same kind, and
`AppContext::createBackend` answers with it.

## InputSwitchEvent

Raised on `AppContext::events()` at every step of either fade. `Input::mouse()` and
`Input::keyboard()` return the factors.

**Every visible window repaints whole**, since a rule reading `RuleInput::Keyboard` or
`RuleInput::Mouse` can sit on any control.

## FocusVisibilitySwitchEvent

Raised on `AppContext::events()` when `AppContext::alwaysShowFocus` is written.
`AppContext::focusAlwaysShown` returns the answer.

**Only the focused control re-reads its state** - FormBase::invalidateFocusedState, in the form
it stands in - since VisualStateIndex::Current is the one thing the answer reaches.

## ConfigFolderSwitchEvent

Raised on `AppContext::events()` by AppContext::ensureConfigFolder and
AppContext::deleteConfigFolder, where the folder comes or goes. `AppContext::configFolderExists`
returns the answer.

**A control showing the answer re-reads its state on it.** One page of the menu can make the
folder while another stands - Check automatically does, and Keep settings on this PC re-reads.

## ScaleSwitchEvent

Raised on `AppContext::events()`. `AppContext::scalePercent` returns the percent.

**A form can hold its scale.** FormBase::holdScale keeps it at the scale it is drawn at until
FormBase::followScale, as ScaleSlider does for the length of a drag. On a form with no parent
form, both calls do nothing.

## SystemColorModeEvent

Raised on `Platform::events()`. It carries nothing - ask `Platform::systemColorMode` again.

One change raises one event, however many windows the platform heard it through.

## KeyDownEvent::isRepeat

**A key acts on every repeat** - that is what makes a held arrow travel. Only the first press
counts as a reach for the keyboard.

## KeyDownEvent::stamp

**Empty on a key nobody pressed** - a shortcut the framework raised for itself.

## KeyDownEvent during a drag

**The pressed control's chain is told first**, from the control the mouse went down on up to the
root, and the focused chain after it - what the first walk reached is not told twice. Escape
cancels a carry this way whichever control holds the focus.

## FileDragEvent

A form receives Over, Leave and Drop from the desktop. The position is in form coordinates.
The files can arrive with Drop. Check canCopy and canMove before answering with an action.
None refuses the drop. On Drop, report Move only after moving the originals.
If ask is set, let the user choose among the allowed actions before handling the drop.
Dismissing the menu leaves the action at None. On Windows, opening a menu or confirmation
during a drop requests focus for the receiving window and raises the popup above the source
window.

**The source can supply a preview.** Set image to the tile bitmap and hotspot to the pointer
offset in pixels from its top left. When a Windows drag returns to a window on its source
thread, the target receives the original image and hotspot. Draw the image at the drag position
minus the hotspot and remove it on Leave or Drop. On Wayland the compositor draws the image.

**The target supplies the hint.** During Over, write the action and destination to `*nativeHint`
if the optional has a value. An empty string requests the standard label. If the optional has
no value, the target can show a hint of its own. Hide it on Leave and before handling Drop.

## WindowFrame

**The form states the design through IPlatformWindow::setFrame**, and the platform answers with
what it applies in IForm::wnd_resize.

- Maximized, fullscreen or docked - no margins, no corners, no border.
- Snapped or tiled - margins, no corners.
- A platform that cannot composite a frame - no corners.

**The border is drawn around the root**, in the margins, which hold it and the shadow past it. The
root's padding is its own and stands inside the border. A window with no margins shows no border:
a maximized window's root meets the edges of the screen. The shadow is cast around the border's
outer edge, whose corners are concentric with the root's.

**Win32 keeps the border inside the window rect**, so a snapped window's border stands inside the
rect it was snapped to. A tiled Wayland window's border stands just outside its tile.

**The overhang is the platform's alone.** Win32 sizes a maximized window past the screen by its
resize borders, and the overhang says by how much. The form takes it off, so FormBase::geometry is
what the screen shows. Wayland reports none.

## WindowPlacement

**Every field is the form's own knowledge** - the anchor in the parent window's coordinates, and
what the content measured. Where the window lands is the platform's answer.

## Platform

**One platform per build.** `createWindow` is answered by the platform built for the display
server, Win32Platform or WaylandPlatform. It owns the clipboard, which a form reaches as
FormContext::clipboard.

## Platform::createFormsConfigSchema

**The shape is the platform's, and the platform alone reads it** - one section per form named.

- Win32 - the normal geometry in screen pixels, whether maximized, and whether held above the
  others.
- Wayland - the normal size in surface pixels and whether maximized, per form, plus one session id.
  Where a window was is the compositor's to keep.

## Platform::restoreFormPlacement

Called once per form, before its first placement, with the whole Forms section. It hands the
window what it read, and the first placement does the placing.

**On Wayland the order is the protocol's**: a toplevel is named to its session before the first
commit of its surface, which that placement makes.

## Platform::storeFormPlacement

**Called while the window is still up** - on hide, and a close hides first. That is the only time
its placement can be read.

## Platform::addFormToSession

**For the run in which the user allows storing.** A window made before then has no session, and
its surface is already committed, too late to restore. It is added to a session instead, which
keeps its place for the next launch.

Win32 tells the window manager nothing, and the call does nothing there.

## Platform systemColorMode

- Windows - the app mode of the personalisation settings.
- Wayland - the XDG desktop portal's color scheme. A desktop stating no preference - GNOME's
  default look, or a session without a portal - reads as Light.

**On Wayland the first call waits up to a second for the portal**, so the first window opens in the
desktop's mode. A later answer arrives as a SystemColorModeEvent.

## Platform::events

**One dispatcher for the process**, there before the first window is made and after the last is
gone. It raises SystemColorModeEvent.

## Platform::pickFolder

**The dialog is the desktop's own**, with the places and shortcuts the user expects. It runs to its
close, and returns nothing when canceled or when the platform has none.

- Windows - the form's window is disabled under it.
- Wayland - the XDG portal's dialog, modal to the form's window as far as the desktop allows.

**Ask from a toplevel.** A popup closes when the dialog takes the focus.

## Platform::pickSaveFile

**Save As opens over the supplied form.** Give it a suggested file name and use the returned
path for the write. The result is empty if the user cancels or the desktop cannot pick a path.

## ScopedWaitCursor

It puts back `Platform::cursor` as read when it was built, a system sizing arrow included. So
scopes nest, and a drag keeps its arrow.

## AppContext animator

**One controller steps every animation** - control state fades, glides, a tooltip's alpha, the theme
crossing - on one UiTimer. A control runs its own through Control::animate.

## AppContext applyResolvedTheme

Pass the theme, its baked colors and its resolved style metrics. Both the colors and the metrics
must use this application's element table. The context copies them, so the caller can continue
editing the theme.

**Style metrics take effect immediately.** Colors and lightness can change independently.
A new transition starts from the colors currently on screen. Editing the same theme at the
same lightness updates the destination of a running transition. With no transition in progress,
the edit takes effect immediately.

## AppContext createBackend

Returns a backend of the kind the application is on at that moment, so a window opened after a
switch matches the others.

The CPU backend is always there. The GPU backend is the one the application names - see
Application - and `gpuAvailable` says whether it did.

## AppContext backendChoice

The `BackEnd` node of the `Performance` section holds `CPU` or `GPU` and defaults to `GPU`.
**Changing it switches every window.** The context raises BackendSwitchEvent.

The node is available when the application supplies a GPU backend. The first window opens with
the backend selected in the config.

## AppContext scale

The `Scale` node of the `Interface` section: the percent of the design everything is drawn at, 100
by default. **Writing it rescales every window** - the context raises ScaleSwitchEvent.

`scalePercent` is the percent taken, held between `k_minScalePercent` and `k_maxScalePercent`
because the config is text the user may edit. It is read as the context is built, so the first
window opens at the stored size.

## AppContext renderScale

The `RenderScale` node of the `Performance` section: the share of the window's pixels the scene is
drawn at, as a percent, 100 by default. **The application draws its scene at that share and scales
it to the window.** The framework holds the answer and the Settings row; the application's draw
path does the rest.

The node is present when the application sets `ApplicationProperties::offersRenderScale`, and the
Settings row is hidden where the application offers none. The GPU backend draws at the window's
pixels, so the row is hidden while it is the one drawing.

## AppContext renderScalePercent

The share taken, as a percent. It is 100 where the application offers no render scale. A config
naming a value between two offered shares is brought to the nearer one, and the node is written
back.

## AppContext k_renderScalePercents

The shares the Settings row offers, growing from the smallest to the whole window's pixels: 25, 33,
50, 75 and 100. A share below 100 draws the scene into a canvas at that fraction of the panel's
pixels, then scales that canvas up to the panel.

## AppContext k_defaultRenderScalePercent

The share a scene is drawn at until the user picks one: 100, the panel's own pixels.

## AppContext alwaysShowFocus

The `AlwaysShowFocus` node of the `Interface` section, off by default: whether the focused control
wears its ring whichever device put the focus there, where by default the keys alone do.
**Writing it re-reads the focused control** - the context raises FocusVisibilitySwitchEvent.

## AppContext::configFolderExists

**Storing waits for the user's permission**, and the config folder is that permission. With the
folder there, the application reads its config on every start. The flag is read off the folder at
start, set by ensureConfigFolder and cleared by deleteConfigFolder, each raising
ConfigFolderSwitchEvent.

A window's placement waits for it too: there is no config to restore from, and on Wayland no
session is asked of the compositor.

## AppContext::ensureConfigFolder

**The one place a config folder is made**, which is the user allowing storing. The question that
leads here names the folder, so what appears on the disk is what the user read. With no
appDataPath, it makes none.

## AppContext::deleteConfigFolder

**The whole folder goes**, because the folder is what the user was asked about.

- The publisher folder above it goes too once empty. Another application's settings, or the
  publisher's `Share` folder of themes, keep it.
- The application data root always stays - with no publisher named, it is the folder above.
- The first refusal stops the walk, so a folder held open elsewhere leaves the rest in place.

The config goes on answering from memory, with nowhere to be written.

## AppContext::k_mainFormName

**Two places must agree on it.** ApplicationBase names it in the Forms schema, and the application
hands it to FormBase::setConfigName before the main window's first show. A config name missing
from the schema has nowhere to be written.

## AppContext restoreFormPlacement

**Acts only while the config folder exists** - see configFolderExists. A form asks for it through
its config name, set with FormBase::setConfigName, before its first placement.

## AppContext storeFormPlacement

**Written whether or not the folder exists** - the folder decides when the config is saved. An
application that saves at its first exit, as the Themes app does, restores the placement from its
second run.

**While the folder exists, the window also joins the compositor's session** - see
Platform::addFormToSession. Ticking Keep settings on this PC needs no restart.

## IForm wnd_userFrameStarted

**The user has taken the window's frame**: its caption is being dragged, or an edge is. Theplatform calls it as the gesture begins - on Win32 from the frame press and from the system's own
move or size command, on Wayland as a toplevel is handed to the compositor or as the client starts
moving or sizing a popup. A popup has no move or size request of its own, so the client tracks that
gesture to its release.

A form that lets the user frame it stops fitting itself to its content here, and stops following
the control it was placed on - see FormBase setUserResizable. Every other form is told and does
nothing with it.

**A frame gesture holds the whole popup stack.** The popup being moved or sized is held by the
form it stands on; a form that owns the stack finds the hold before it takes the chain down.
`wnd_userFrameEnded` is what lets it go.

## IForm wnd_userFrameEnded

**The form's frame gesture is done as far as it can see.** On Win32 the system's move or size loop
has ended. On Wayland a toplevel is told as the gesture is handed over, and a popup the client
frames is told on the pointer release that ends it.

A form that held a popup through the gesture, or was held by its owner, lets it go here - see
FormBase setUserResizable.

## IForm wnd_framePress

**A press has landed on the frame before it is a move.** The platform calls it as the press that
could start a drag or a size is taken, so the form can hold the popup before the focus change that
press causes reaches its owner. `wnd_userFrameStarted` follows once the press has traveled, or an
edge is taken.

## IForm wnd_frameRelease

**The frame press ended without a move or a size.** The hold taken by `wnd_framePress` is let go
here. A gesture's own `wnd_userFrameEnded` is the release it gets instead.

## IPlatformWindow::showWindowMenu

Maximize, Minimize, Move, Close and whatever else the desktop adds. A window drawing its own title
bar has to ask for it. The form asks on a right mouse click over the title zone that no control
claimed, with that press's stamp.

**The commands are the system's.** One chosen arrives as WM_SYSCOMMAND on Win32 and as configures
on Wayland, so a Close goes through wnd_closeRequested.

## IPlatformWindow setFullscreen

**A request, and the state is the answer.** `setFullscreen(true)` asks for the whole of the screen
the window stands on, and `setFullscreen(false)` for the placement it left - its size and place,
and maximized where it was. `isFullscreen()` reads what the window is, and
IForm::wnd_fullscreenChanged says when that changes - see FormFullscreenChangeEvent.

- Win32 - the state changes inside the call.
- Wayland - the compositor decides. The state changes with a later configure, a request may be
  refused, and the compositor may enter or leave fullscreen on the user's own word.

**A shown dialog takes it.** A menu and a tooltip stay as they are, and so does a window that is
not shown yet.

**The window wears no frame while it is fullscreen** - see WindowFrame - and the system moves,
sizes and snaps nothing of it. `isMaximized()` then answers for the state under the fullscreen
one - what the window comes back to on Win32, the compositor's own state on Wayland - so
`isFullscreen()` is the one to read first.

**The config keeps the placement fullscreen was entered from**, and no fullscreen state - see
Platform::storeFormPlacement. An application closed fullscreen opens in a window, unless a
compositor restores the state from its own session record.

## IPlatformWindow setScreenHeldOn

**While it is set, the system's idle state is held off**: no screensaver starts, and the display
is not dimmed or turned off for want of input. `setScreenHeldOn(false)` lets it go. It is a switch
with no rule of its own - FormBase setKeepsScreenOn turns it with the window's focus.

- Win32 - a power request the window owns, asking for the display. `powercfg /requests` lists it
  while it is set.
- Wayland - an idle inhibitor on the window's surface. The compositor honors it while it counts
  the surface as seen, and a compositor without the idle-inhibit global holds nothing.

**The hold goes with the window**, whatever the switch said last.

## AppContext updateCheck

Built from AppParams::updates and the version, and alive as long as the context, so an answer
outlives the page that asked.

**It asks when the user does**, through the Information page's button, and at the application's
start where Check automatically is on - see UpdateCheck::startIfDue.

**The last answer is kept in the config** under `UpdateCheck`, where the check is available and the
user allowed storing.

## UpdateSource

ClaFi's own applications publish from `clafi-fw/cpp` under tags such as `WhatsClip-v0.1.2`, so
WhatsClip's prefix is `WhatsClip-v`.

**Both parts go into addresses as written**, so neither may hold a character an address would
escape. An application naming no repository has no update check.

`historyFile` names the update history in the application's config folder. Its default is
`UpdateCheck.cfg`.

## UpdateCheckEvent

Raised on the UI thread each time the state moves:

- `Checking` when start asks, then `Latest`, `Newer` or `Failed`.
- `Latest` or `Newer` from a stored answer read back from the config.

An answer that changes nothing raises nothing.

**Call start from outside the handler** - start replaces the fetch whose done event the handler
may be running in.

## UpdateCheck

**One GET to GitHub** lists the tags that start with the prefix. A tag is taken for a published
release - the release recipe creates the two in one step.

Each version reads as major.minor.patch, and a tag that reads otherwise is skipped.

- `Newer` - a tag is above the running version.
- `Latest` - none is above it, a version bumped and not yet released included.
- `Failed` - no connection, a redirect, a status other than 200, or a body that is not a JSON
  array. GitHub answers 403 past sixty unauthenticated requests an hour from one address.

**A failed check leaves the last successful result intact.** `failureMessage()` describes
the failure. `lastSuccessfulCheckAt()` returns the time of the last successful check, or an
empty optional if none has succeeded. If a newer release is known, `newerReleaseUrl()` still
links to its release page.

## UpdateCheck::createConfigSchema

- `AnsweredAt` - UTC to the second, as `2026-10-04T09:20:34Z`.
- `NewestVersion` - the newest published version as its tag spells it after the prefix, newer or
  not. Empty where no tag is published.
- `Automatic` - true where Check automatically is ticked. False by default.

The first two are text. AppContext keeps the section under `UpdateCheck`.

## UpdateCheck automaticChecksEnabled

`automaticChecksEnabled()` returns false until `bindConfig()` supplies a section.
`setAutomaticChecksEnabled()` writes the setting to that section. It persists across runs
when the user allows settings storage.

## UpdateCheck bindConfig

`bindConfig()` reads the saved result and watches for changes to the section.
If a history file is specified, the most recent valid result from either source takes
precedence. A missing or invalid timestamp causes the check to ignore that result.

**The check compares the stored version with the running version.** If the running version
matches or exceeds the recorded version, the state is `Latest`.

## UpdateCheck::start

The request starts only when `isConfigured()` returns true and no check is in progress.

**Call it from outside an OnChange handler** - start replaces the fetch whose done event may be
raising that handler.

## UpdateCheck startIfDue

**The user must enable automatic checks.** Window applications call startIfDue after loading
their settings unless ApplicationProperties::checkForUpdatesAtStartup is false. An application
that defers the check calls startIfDue when its chosen mode starts.

**The application records an automatic attempt before sending the request.** Another launch
within 24 hours skips the request even if the first launch failed or closed during the check.
A recent successful manual check also postpones the next automatic check. A manual retry is
available immediately.
