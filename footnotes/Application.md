# Application

The words that do not fit above a declaration.

## Application

**The CPU backend is every application's**, and the GPU backend is the application's to name.

- `Application<Win32Platform>` draws on the CPU and offers the user no choice.
- `Application<Win32Platform, Direct2DBackend>` carries both, and starts on the one the config
  holds - see AppContext::backendChoice.

## CommandLine

**The command line owns the argument text.** Keep it alive while using the string views from
`positionalArguments()` or `optionValue()`. An option given several times keeps its last value.
Use `hasOption()` to check a flag because a flag has no value.

## handleStandardOptionsAndErrors

**Return the exit code when the function supplies one.** It handles `--help` and `--version`
before reporting the first parse error. An empty result means the application can process its
own options and positional arguments.

## reportCommandLineMisuse

Return `reportCommandLineMisuse(commandLine, error)` for invalid command-line arguments.
It writes the error and the command's usage to the error stream and returns
`ExitCode::Misused`. Omit the error to print the usage alone.

## ApplicationBase finalize

**The config is saved at exit** wherever the user allowed it - finalize calls `saveConfig(false)`.
An application that never saves still keeps its theme, its window placement and the diagnostic
window's state.

## ApplicationBase saveConfig

- `saveConfig(false)` writes only where the config folder exists, which is the user's permission
  to store. Saving early is harmless - the save at exit writes again.
- `saveConfig(true)` makes the folder first. It is for an application that stores without being
  allowed to.

## ApplicationBase config

**The config is loaded before the application's own code runs**, so it already holds what the
user chose. Write a default of the application's own only where `configFolderExists()` is false.

## configSharePath

`<publisher>/Share/`, beside the folders of the publisher's applications. An application that sets
`usePublisherThemes` connects to the `Themes` folder there. The path ends with a separator.

## themesPath

The connected publisher theme folder. The path is empty when the application leaves that folder
disconnected or the platform supplies no config root.

## AppMenu

**Select AppMenu in the application build.** List `AppMenu` in `<target>.bricks.txt` and import
`ClaFi.App.AppMenu`. Browser and DocumentPages include it automatically. AppMenu also supplies
`ClaFi.App.Settings`, `ClaFi.App.Information`, `ClaFi.App.ThemePicker` and `ClaFi.Controls.AppButton`.

Each AppButton opens a popup with a TabbedBox. The strip lists these items from top to bottom.

- the application's pages - see connectAppPage;
- the application's commands - see connectAppCommand - then Show diagnostic, where
  Diagnostic::Options::enabled, and Exit;
- a rule, then Information above Settings, at the foot.

**Exit asks the window to close**, as its close button does, so a page holding unsaved work can
refuse.

**It opens on the page it was left on**, stored by caption under AppMenuPage. A caption the strip
does not have opens Settings.

**The menu keeps the size it was placed at**, so a section opened on Settings never moves an edge
under the pointer. Its floor fits the Settings page with every section open.

## connectAppMenu

With AppMenu, WindowApplicationBase calls this during initialization. It keeps the returned
connection for the lifetime of the application. The connection opens the menu when the action
runs. The menu also registers the application's link scheme.

## AppMenuPage

The page every backstage page is built on: a vertical Stack of sections, each an expander whose
caption heads a column of options. addGroup adds a section and returns its column. Collapsing a
caption hides its options, and the caption is drawn as a divider with no surface under the options.

## AppMenuPage addSection

**Hide the section, not its options.** A section draws its caption and line itself, so one whose
options are all hidden still shows them.

## AppMenuPage anchorOption

**An anchor names a control on the Settings page.** Register it after adding the control, and use
its name as the fragment in a Settings URL. Give each anchor a unique name within the page.

## SettingsPage

The options every application has, then the application's own groups - see connectAppSettings -
on a box that scrolls, with the Keep settings check at the foot. The page is built each time the
menu opens, so every option is read where it lives.

**The bar is always shown**, so a section opening or closing moves nothing across the page.

- **Theme** - a ThemePicker and a button for each color mode setting. A theme
  tried on goes when the menu closes.
- **Scale** - a ScaleSlider, a percent per unit, writing AppContext::scale, and every window takes
  it. The readout after the slot shows the percent that was taken.
- **Always on top** - for the application's window. It is hidden where the platform has no
  keep-above - see IPlatformWindow::canSetAlwaysOnTop.
- **Always show focus** - writes AppContext::alwaysShowFocus: the focused control wears its ring
  under the mouse too, where by default only the keys put one on.
- **Backend** - a button per backend, writing AppContext::backendChoice, and every window
  switches backend. The row is hidden where the application named no GPU backend.
- **Render scale** - a button per share, where ApplicationProperties::offersRenderScale states
  them. The row is hidden while the GPU backend draws, since that backend draws at the window's
  pixels. The Graphics section is visible when either setting is available.

**Keep settings on this PC is the config folder** - see AppContext::configFolderExists. Ticking
asks, then makes the folder and writes the config at once. Clearing asks, then deletes the folder
with everything in it. In each question, a part of the path whose folder exists is a link to it.

## GraphicsSettings

**Settings and the scene menu share the same two rows of tool buttons.** The active backend and
render scale are highlighted. Clicking either active button keeps the menu open. Pass the Settings
page to the constructor to register links to the available controls.

**Clearing Max frame rate selects Auto.** The field shows the playback display's refresh rate.
Enter a rate from 1 to 2000 FPS to keep a fixed cap when the playback display changes.

## ThemePicker

The Settings combo box lists each theme with its name and icon. A lane holds up to ten themes.
Read the selected path with `selectedThemePath()`. Call `setSelectedThemePath(path)` to select
a theme in the list. An unknown path selects the default theme.

**Moving through the list previews each theme.** Closing the list on another theme saves its
path. Closing it on the original theme restores that theme. The picker rebuilds the list when
a theme folder changes.

## ScaleSlider

**The slider's own form is drawn at the scale it sets**, so from the press to the release the form
keeps a scale of its own - FormBase::holdScale, then FormBase::followScale. Arrow keys and end
buttons take no hold: each is a step, so the form grows a percent at a time.

## InformationPage

The Information page of the application menu, top down:

- the name, with the version beside it,
- the update rows when `updateCheck().isConfigured()` returns true,
- the publisher, AppParams::site, AppParams::description, the paragraphs from
  AppContext::addInformation, the application's required theme elements, and the framework.

**Theme compatibility starts folded.** Click the chevron beside the heading to show or hide
the list. The comma-separated line includes each style required by the application and its
selected bricks once. Copy it into the Required elements field in Themes.
Set InformationPageOptions::showThemeCompatibility to false to omit the heading and list.

**The name is a Text**, and its inks show wherever the name does. The plain text is the identity -
the config folder, the application id and the native window title are made from it.

**Added paragraphs are plain strings**, for facts the application learns at startup. Every address
from https:// to the next blank in one becomes a link.

**Every text is a read-only TextBox**, so its links work and it can be selected and copied.

**The first update row shows the status on the left** and the check button on the right.

- Unchecked - "No update check yet".
- Checking - "Checking for updates…", the button dimmed.
- Latest - "You're up to date".
- Newer - "Version 0.2.0 is available", a link to the release page.
- Failed - "Could not check for updates", and the button reads Try again.

**The second row shows the last-check age on the left** and Check automatically on the right.
It reads "Last checked: Never" until a check returns a result, then "Last checked: Just now".
The age is worked out when the page is built and when the check moves.
The page can show a saved result from an earlier run. See UpdateCheck::bindConfig.

**Check automatically allows a check at startup**, at most once in 24 hours. An application can
defer that check with ApplicationProperties::checkForUpdatesAtStartup - see UpdateCheck::startIfDue.
The value is kept in the config, so ticking it where no settings folder
exists asks for one first - see allowSettingsStorage. The box stays clear where the answer is no.

**A newer release is told at start as a notice**, where Check automatically is on - found by the
check made then, or kept from an earlier run's answer where no check is due. Visit opens the
release page, and its tooltip shows the address. A check made later from the page raises no notice.

## AppPageBuilder

**Runs each time the menu opens**, so it reads every option where it lives. It calls addGroup for
each caption and fills the column that comes back:

    connectAppPage(L"Scene", Icons::DotMark::draw, [](OptionsPage& page){
        Stack& picked = page.addGroup(L"Picked Window");
        picked.add<CheckBox>(L"Highlight corners");
    });

## connectAppPage

**Once per application** for each page, in the order the strip shows them. The icon is drawn at the
size of the framework pages' icons, and `Icons::DotMark::draw` holds the slot for a page with no
picture, so its caption lines up with the others.

## connectAppSettings

**Once per application** for each builder, in the order asked. The groups follow the common
options, which keep one place in every application.

    connectAppSettings([](OptionsPage& page){
        Stack& editors = page.addGroup(L"External editors");
        editors.add<TextBox>(PlaceholderText{ L"A command line" });
    });

## settingsFolderText

The standard display includes a heading. ToCreate and ToDelete omit the heading for use in
a question. ToDelete introduces the application data directory with “from”.

**The two paths open separately.** When part of a path is missing, the link opens the deepest
existing folder and the missing suffix stays plain. See AppContext::fileLink.

## allowSettingsStorage

**The question Keep settings on this PC asks when it is ticked**, for any option that means nothing
unless the config is kept. Ok makes the folder and writes the config into it at once. The question
names the folder to be made, so ask it only where AppContext::configFolderExists is false.

## AppCommandHandler

**The menu stays up** unless the handler closes it with `event.closeForm()`. A command that opens a
window closes the menu first, then raises the window on `event.stamp` - a display server weighs a
raise against the click that asked for it.

## connectAppCommand

**Once per application** for each command, in the order the strip shows them. A command that opens
a window states `EndIcon::OpensWindow`.

    connectAppCommand(L"New project", drawNewProjectIcon, EndIcon::OpensWindow,
        [&workspace](ClickEvent& event){
            event.closeForm();
            workspace.showNewProjectDialog({}, event.stamp);
        });

## openAppMenuPage

Stores the caption as the page the menu opens on, then opens the menu as a click on the form's
AppButton does. A caption no page has opens Settings. The stamp is the press that asked, which the
display server weighs the menu against.

## Notices

What the application tells the user on its own time - the answer to work that ran after the click
that asked for it, or a newer release found by a check nobody is watching. `notices()` answers the
one list.

**The main window shows each notice as a card** at its bottom right, the newest lowest. Tab reaches
the answers after the window's last stop, and a mouse click on one leaves the focus where the user
left it. The focus a card held goes back where it came from when the card goes. A notice stays up
until the user dismisses or answers it, or its owner withdraws it.

**A notice is held by a handle**, and the handle by what the notice is about - a project holds the
notice about its source. The handle going takes the notice down, so an answer never outlives its
owner.

**Keep one handle per subject** and assign each new notice to it, which takes the one before down:

    m_notice = notices().post(Notice{
        .icon = MessageIcon::Error,
        .title = title,
        .message = message,
        .answers = {
            NoticeAnswer{
                .caption = L"Settings",
                .run = [](ClickEvent& event) {
                    openAppMenuPage(event.form, AppMenu::k_settingsPageCaption, event.stamp);
                }
            }
        }
    });

## Notice

**The title says what the notice is about** - the command and the file, as in
`Open in editor: Main.cpp`. A notice may come long after the click that started it, and the title
ties it back. The message says what happened.

**An answer is something the application does** about the notice - Settings, Rescan, Release page.
Dismiss follows the answers on every notice.

**An answer's tooltip says where it leads** where the caption does not - the address a Visit opens.

## NoticeAnswerHandler

The click's `stamp` is the press behind the answer, for an answer that asks the display server for
something - a page in a browser, a menu. Its `form` is the window the notice is in.

## NoticeHandle

**Assigning another handle takes this one's notice down first.**

- `standing()` is false once the user has closed or answered the notice.
- `withdraw()` on a notice already down does nothing.

Keep a handle in an object that goes down with the application, never in a static.

## Notices::post

**The handle it returns is the notice's lifetime** - a handle dropped at once takes the notice down
at once.

## Notices::answer

**The notice is down before the answer runs**, so the answer may post a notice in its place, run a
loop of its own, or close the window. An answer to a notice already down does nothing.

## applicationElements

**The application build selects the bricks.** List one brick per line in `<target>.bricks.txt`.
A windowed application includes the shared control groups. A console program lists `Console`
to omit those groups and the automatic diagnostic window.

`applicationElements(properties.elements)` builds an ElementTable from the application's
declarations and the selected bricks. Each element has one owner. A brick can require a style
another brick provides. Article and CodeEditor both require CodeBlock from CodeBlockStyle.

## bake

**The baked rules follow the application's element table.** Each entry holds the resolved rules
and seed for the matching style. An absent style leaves the entry empty. Use the same table
for resolveStyleMetrics and keep it alive while using the results.

## resolveStyleMetrics

**The sizes use the same indices as the baked rules.** The manager resolves each entry
with resolveControlMetrics. A local binding starts with the default sizes.

## resolveControlMetrics

**The element's metrics rule applies after inheritance.** The minimum height of a scroll button
or indicator follows its minimum width. An indicator also has a fixed maximum. A tooltip uses
its own padding or ThemeMetrics::TooltipPadding, including when its style is absent.

## ThemeIconColors

**Prepare the samples when the theme changes.** Construct `ThemeIconColors{ theme }` from the
theme document. The icon holds samples for both modes. Pass it to drawThemeIcon during painting.

## ApplicationProperties

**The app may declare a link scheme.** Set `linkScheme` to a scheme name without its colon.
Without AppMenu, the application registers `linkHandler` directly for that scheme when supplied.
With AppMenu, `scheme://settings` opens Settings. A fragment names the control to focus,
for example `scheme://settings#graphics-backend`. Settings opens the control's containing
sections and scrolls it into view. An unavailable target leaves Settings at its usual starting
position. The optional `linkHandler` answers other destinations on that scheme.

- `elements` lists the application's declarations. The build supplies the declarations of
  selected bricks. An application can require an element a brick provides. See ElementDeclarations.
- `defaultTheme` supplies the Settings caption and the theme used at startup and as a fallback.
  Include each style the application and its selected bricks provide or require.
- `additionalThemes` lists the application's other in-memory themes in Settings order.
- `usePublisherThemes` connects the publisher's shared theme folder to the manager. It defaults
  to false.
- `themesOffered` sets the filter for publisher themes. See ThemesOffered.
- `offersRenderScale` makes Settings show the render scale row for the scene's share of the
  window's pixels. It defaults to false.
- `defaults` states the answers a new config starts on - see AppDefaults.

## AppDefaults

**The answers a new config starts on**, for the nodes the framework's config holds until the user
names another. What is not stated keeps the framework's own: Auto for the color mode, GPU for the
backend where the application named one, and 100 percent for the render scale where it offers one.

- `colorMode` - the side of the theme a window opens on, until the user picks one in Settings.
- `backend` - which backend a window opens on. It is read only where the application named a GPU
  backend.
- `renderScalePercent` - the share of the window a scene draws at. It is read only where the
  application offers a render scale, and a share the row does not offer is brought to the nearest
  one and written back.

## NamedTheme

The default's name is its Settings caption. For an additional theme, the name is also its
Settings identifier. Keep it unique, free of slashes, and stable across releases. The path
`App/Default` is reserved for the declared default.

## ThemesOffered

**StatingEveryElement is the default.** Each publisher file must state every style the
application and its selected bricks require. Every offers all readable publisher files.
Both settings offer the application's declared themes and readable files from its two
`Themes` folders. Both check the default theme.

## WindowApplication

**Supply a named default theme in ApplicationProperties.** The constructor copies the default
and additional themes into its ThemesManager before reading the saved selection. A missing
required style in the default raises `std::logic_error`. The message names the theme, style,
declaring owner and any other groups that require the style.

## themeSubset

**The copy keeps the palette and the selected styles in document order.** Pass
`elements.themeRequirements()` to select the required styles or `elements.styleNames()` for
all bound styles. The copy includes each style reached through `baseStyle` or `backgroundStyle` once.
Empty names, missing references and repeated visits add nothing.

## ControlStyle in a file

Each section in the `Styles` list names a style with `Name`. The file uses `Base` for
`baseStyle`, `StandsOn` for `backgroundStyle`, `Seed` for `seedPigment` and `Dropped`
for `ruleExclusions`. The `Rules` list contains the style's own rules.

The `Metrics` block stores only explicit sizes. The style inherits omitted sizes.
Write horizontal and vertical values in that order, as in `Padding=8 4`, and use a
weight name for a border, as in `Border=Thin`. The file contains the full style list.

## WindowApplicationBase themes

The windowed application owns the manager. Pass it to controls that list or preview themes.

## ThemesManager applyTheme

Puts a theme on without writing the config - the route a preview takes. Without a mode it is worn
in the mode resolvedColorMode answers.

## ThemesManager restoreSelectedTheme

Call it when a preview ends.

## ThemesManager selectedTheme

**An unavailable or filtered theme falls back to the application's declared default.** The config
keeps the path, so a theme that becomes available again can be restored.

## ThemesManager selectTheme

**Writing the path is choosing the theme**, and it is kept between sessions where the user allowed
storing. Use restoreSelectedTheme to end a preview when the selected path is already stored.

## ThemesManager setColorMode

Writes the setting and applies the selected theme in the new mode.

## AppContext::colorMode

**The application has a single color mode setting.** Write it with ThemesManager setColorMode and
ask ThemesManager resolvedColorMode for the mode Auto means.

## ThemesManager resolvedColorMode

Auto answers with the desktop's mode - see Platform::systemColorMode. **It is asked each time a
theme is put on**, so it keeps up with the desktop.

## ThemesManager

The manager holds the application's default and additional themes. It applies the selected theme
when the config path or mode changes. Under Auto it also follows changes to the desktop mode.
The manager discovers `.clafitheme`
files in `Themes` beside the executable and in `Themes` inside the application's config folder.
With `usePublisherThemes`, the manager also serves as the DocumentsFolder for the publisher's
shared themes. `userThemes()` on the manager lists the publisher folder's files.

ThemePicker and themeByPath use these Settings paths.

- `App/Default` selects the declared default. `App/<name>` selects an additional theme.
- `AppExecutable/<stem>` selects a file in `Themes` beside the executable.
- `AppConfig/<stem>` selects a file in `Themes` inside the application's config folder.
- `User/<stem>` selects a file in the publisher's shared `Themes` folder.

The folder identifies a file independently of other themes with the same name. The Themes editor
lists documents from the selected storage. It writes its default theme to each new file.

**The theme file stores its required elements.** Copy the line from Theme compatibility on the
application's Information page. In Themes, open Properties, select Required elements and click
Paste to add names to the list. All listed names are required. The checkboxes
select names for editing. The editor adds missing elements at the root and keeps existing styles
in place. To rename or delete a required element, first remove its name from the list.

## ThemesManager acceptsTheme

Checks a theme against the publisher filter. See ThemesOffered.

## ThemesManager offersTheme

Checks that the file is readable and applies the publisher filter for the `User` root.
ThemePicker and themeByPath use this check.

## ThemesManager statedTheme

Returns the fields that differ from the application's default theme.

## ThemesList

`listViewMode` applies to the items inside the group. Changing views leaves the group expanded
or collapsed as it was. Large icons shows each theme's preview surface. In the other views
the palette appears beside the name.

The list shows storage folders or the selected storage's theme files as tiles. Pass a
DocumentStorageView to supply the folder and its document reader. The list implements IDocumentTiles
for DocumentsHomePageBase.

**The host scrolls the list.** A page puts it on its own scrolled column, and a window gives it a
box - `createBody<ScrollBoxWith<ThemesList>>`.

**A rebuild restores the current file name.** Use selectFileNameAfterRebuild to select a file
whose tile has yet to be built.

**The host acts on the themes.** A tile raises a rename, a delete or an open, and the host answers
through DocumentEditHandler, DocumentMenuHandler and the click events.

**The list is a picker by default.** A host states `SelectionMode::Multi` where a command acts on
several themes. Only a user tile can be selected.

## ThemeTile

**Each tile owns the theme it reads from its file.** The pointer returned by userTheme is
valid until the list rebuilds or removes the tile.
