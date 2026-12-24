# Browser

The words that do not fit above a declaration.

## ChildPageState

- `Unknown` is the initial state. The breadcrumb shows a menu if the page already
  has children, for example after a tab has opened a descendant by path.
- `Expandable` shows a menu even for an empty list. A folder can display “No items”
  now and list newly added files the next time it opens.
- `Cached` means the list is complete. The browser reuses it until the page is refreshed.
  An empty cached list has no menu.

## PageData

`findChild(name)` looks for an existing direct child. `appendChild(name, initialize)`
always creates a child. `appendChildPath(path, initialize)` creates a page for every
segment of a relative path.

`findOrCreatePath(path, initialize)` expects the first segment to match the current
page's name. It returns `nullptr` on a mismatch. Otherwise it follows existing children
and creates only missing segments. The initializer runs once per new page.
`BrowserControl::findOrCreatePageData(path)` first asks for the canonical path and
starts the lookup at the home page.

`depth()` counts links to the root. `topLevelPage()` returns the first page below
the root, or the root itself when called on it.

`moveChildTo(child, index)` reorders the owning pointers. A tab keeps the same page
address. `pruneChildrenFrom(index, keepPage)` checks only direct children at or after
the index and keeps them in order. Removing a child removes its whole subtree.

## NavigateToPageEvent

The initiator is the breadcrumb or menu item the user selected. The browser can anchor
a prompt about unsaved work to that control before navigating.

## GetRootCrumbIconEvent

The root breadcrumb requests an icon size and a button layout. A zero size hides the icon.
`BrowserControl::rootCrumbLayout()` supplies the event's `buttonLayout`. Use
`ButtonLayout::IconLeft` for an icon beside the title or `ButtonLayout::IconOnly` for an icon
with the title in a tooltip. Menu items set their own icon sizes.

## CanRenamePageEvent

Asked only of the crumb for the page on screen, each time a gesture would open its editor. The
answer is never kept. A page without a yes has no editor.

## RenamePageEvent

**The name and the answer travel in the accept event.** To refuse, call AcceptEditEvent::refuse
with the reason. The editor stays open with the reason over it and the value still in it.

## RequestChildPagesEvent

The breadcrumb raises this event before opening its menu. The browser checks
`PageData::childPageState` and loads the children unless the list is cached.
The menu reads `PageData::children` after the handler returns.

## CrumbHit

Call `bar.crumbAt(hit)` to find the visible crumb containing the hit. The result pairs the
control with the page bound to it, including for a hit on the dropdown arrow. An unbound or
hidden crumb, bare bar space and a hit outside the bar all give two null pointers. The bar
reuses controls, so resolve the hit again after navigation.

## BreadcrumbBar

`setPagePath(page)` reuses existing breadcrumbs. Pass `nullptr` to clear the bar.

**The root and current page stay visible.** On narrow bars the middle of the path folds
into the root menu. The bar takes any remaining shortfall from the widest visible crumbs.

**A derived browser can edit the full address over `crumbs()`.** Pass the bar as the target
of InPlaceEdit::run. Add commands to `navigationBar()`. The browser calls `pathChanged`
after it updates the path for the selected tab.

## ShowAnchorEvent

Raised on the page when its tab moves to a Url, once the page is shown and the crumbs are
rebuilt:

- when the url changed - another page, or another anchor;
- when this show built the page - a restored tab, or a new tab opened on a url.

Selecting a tab whose page exists raises nothing, so the page keeps its place. A goTo to the url
the tab is already on raises nothing either. An empty anchor means the page itself.

**The position says whether the tab has stood here before.** Back, Forward, a tab restored from
the settings and a page built again (see BrowserControl rebuildPage) carry the position the page
stood at, and the page is put back there once it is laid out. A first arrival - a link followed, a
tab opened on a url - carries none, and the page shows the anchor.

**Send a pick of one of the page's anchors through the browser** as a url, and show the anchor when
this event names it. Then the url a tab stores always matches what its page shows. A pick that is a
selection on the page rather than a move goes through BrowserPage setAnchor.

## Visit

Each visit keeps the URL, the page's logical position, its current control and the offsets of
its scroll boxes. BrowserControl shows the next page while the outgoing page can still pass on
focus. On Back and Forward, it restores the saved control and places the scroll bars directly
after layout. A focus in the search box or elsewhere outside the page stays there.

The browser identifies fixed controls by their place in the page. A page calls
`identifyHistoryControl` for items that can change order, using a name that will identify the
same item when the page is built again. A page that builds its controls asynchronously overrides
`contentReady` and requests layout when its items are ready.

Offsets use design units. When layout moves the current item within its scroll box, the browser
accounts for that movement to keep the item at the same place in the viewport. A page can name
a `scrollAnchor` for a viewport whose position follows a URL anchor. SeeDocs uses the selected
document item for this purpose. If the item is gone, the saved offset is used.

## BrowserPage setAnchor

**A selection is not a move.** The tab's url takes the anchor, the entry is stored, and nothing
travels: the history is left as it stands, but for a nearest entry naming the url now on screen,
which goes as a replace drops it. No ShowAnchorEvent is raised - the page knows where it is. So
the url a tab leaves by a link carries the item the user was on, and Back brings it back.

A page going down with its tab already off it is not heard: what a dying page says of its
selection is not the tab's.

**What a page reports while it is being shown is dropped.** A focus carried over to a page lands on
its entry, a place the user did not pick, and the anchor the tab arrived at is shown after the
show - see ShowAnchorEvent.

## BrowserPage viewPosition

A page can supply a logical position to reconstruct its content when a visit returns.
PascalScripts gives the index of the current search match, which selects the results page that
contains it. BrowserControl then restores the control and the viewport from the visit. Pages
that need no logical position keep the default.

## BrowserTab browserPage

**The loaded page can differ from the destination.** A restored tab can have page data and no
page yet. During navigation, the loaded page's pageData identifies what it displays and the
tab's pageData names the destination.

## BrowserControl currentTab

The selected tab in the strip, or null if there is none. During a switch the page control may
still show the outgoing page. Use browserPage on the selected tab to inspect its loaded page.

## BrowserControl renamePageData

**A page keeps its identity when it changes parents.** Supply an unused name and a new parent
outside the page's subtree. Omit the parent to keep the current one. Tabs and history entries
follow the page and its descendants. The caller handles changes to the underlying data.

## BrowserControl rebuildPage

**For a page whose source changed under it.** The page's position is read, the page goes, and the
selected tab's page is built again at the url and the position - an ordinary ShowAnchorEvent with
the position carried. Nothing is recorded. A tab not selected only loses its page, and gets it
back, at that position, as it is selected.

## HistoryAction

**Use `Push` for a new visit.** This is the default for `goTo`. The tab adds the previous
visit to its back history, keeps up to 50 visits there and clears its forward history.

Use `Replace` when stepping through anchors should leave a single visit in the history.
The tab keeps both stacks and removes the nearest visit on either side if its URL matches
the new URL.

Only a change of URL updates the history. Selecting a tab, navigating to the current URL
or refusing a move leaves the history unchanged.

Back and Forward ask `canLeavePage` and raise ShowAnchorEvent. Moving several steps
transfers the intervening visits to the other stack in visiting order.

- Alt+Left and Alt+Right run Browser::Actions::back and forward. A text box with a jump history
  answers Alt+Left first.
- A mouse side button travels from anywhere inside the browser.
- A right mouse click on Back or Forward lists its stack, nearest first.

**Entries are visits**, a url each, so traveling to a page a fetch dropped builds it again. A
rename rewrites the entries at or under the page, in every tab. The stacks live in the tab's own
file, read when the tab is first selected.

## OpenTarget

Use `OpenTarget::CurrentTabDeferred` with `openUrl` when navigation could destroy the
control handling the input. The browser waits for the handler to return before navigating
in the current tab. `Current` navigates immediately. `Background` opens a new tab and
keeps the current tab selected.

## resetToHome

**For a browser whose whole tree is replaced** - another project opened in the same window. The
tabs go with their settings and history. Home is built again as initialize built it, so its list is
fetched afresh, and the new tab is selected.

## BrowserSettings

**The application config** holds the selected tab's id and an entry per open tab - id, title, url,
where its page stands in view and what the application adds. A tab not yet opened shows from that
entry alone.

**Each tab's own file** holds the rest - the browser's history (k_tabFileSchema) and the
application's tab schema. It sits in the OpenTabs folder beside the config file, named by the tab's
id with the config's extension.

- It is read when the tab is first shown, so a tab never shown is neither read nor written.
- A new tab starts empty. The next save writes over any file a closed tab left under its id.

**Tab files are saved with the application config**, and files no entry names are removed then.
Closing a tab changes nothing on disk until that save.

## BrowserControl loadChildPages

In `initializePageData`, set `page.childPageState` to `ChildPageState::Expandable` if
the page should offer a menu before any children are known.

In `loadChildPages`, call `ensureChildPage(parent, name)` for every child in menu order.
An existing child keeps its address. If two sources list the same name, the first
occurrence determines its position. The browser removes missing children unless a tab
still uses the child or a descendant.

Leave a directory expandable to read it each time the menu opens. For a stable list,
set `page.childPageState` to `ChildPageState::Cached` after loading it.

## BrowserControl

**Select Browser for an application with its own pages.** List `Browser` in
`<target>.bricks.txt` and import `ClaFi.Browser`. Browser selects AppMenu for the title bar
button. The DocumentPages brick includes both.

Use `refreshPageData(page)` to clear the title, set the child page state to `Unknown`
and call `initializePageData`. Use `refreshPageSubtree(page)` to do this for the page
and its existing descendants, parent first. Tabs and history keep their page pointers.

**Closing the window asks about unsaved work when it would be lost.** A page's work waits in its
tab's view state for the next run, and that reaches the disk only where the config folder exists.
Where the folder is missing, the browser asks canLeavePage of every tab with a page, under that tab.
The first no keeps the window up. DocumentsBrowserBase asks Save, Discard or Cancel.

**Closing tabs with mouse clicks keeps a close button under the pointer.** The tabs after a closed
tab slide into its place at the widths they have, and the tabs before a closed last tab widen into
the room it leaves. Where the title has narrowed the tabs to one width, the next close button lands
where the last one was, so clicks in one place close one tab after another. The tabs are laid out
in the whole room again once the pointer leaves the title bar - the row of tabs and the crumb bar
under it - or a tab is opened. A tab closed by a key lays them out at once.
