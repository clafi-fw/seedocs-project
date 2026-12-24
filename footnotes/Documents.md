# Documents

The words that do not fit above a declaration.

A documents application browses folders of files of one kind. A folder page lists subfolders
and files. A document page edits one file, and the tab holds the document as it is on screen.
The application states the kind, the editor control and what its tool bar adds.

## StorageDefault

Give each default storage an absolute folder location, an optional display name and its read-only
setting. A read-only default also protects a registration the user already has for that folder.

## DocumentKind

Use `singularName` and `pluralName` in the form messages need, such as "script" and "scripts".
Set `defaultFileStem` to a name without the extension, such as "New Script". Include the leading
dot in `extension`.

**Use the same key in the tab schema and in `tabContentKey`.** The page looks up its document
node by that key.

## DocumentTemplate

**New opens a menu when the folder offers several templates.** The menu lists them in folder order.
With one template, New uses it directly. With none, New creates an empty file.

Set `defaultFileStem` to override the document kind's default for this template. Leave it empty
to use the kind's stem.

## DocumentsFolder

**The derived folder states the format** - readDocument, writeDocument, drawIcon and isEdited.

**The application owns the format and primary folder.** Its derived `DocumentsFolder` is built
after the platform and outlives the browser. The browser uses its format for each storage.

**The list is read on demand.** A directory change notifies listeners. The next `files()` or
`subfolders()` reads both lists. A missing directory produces empty lists. `filesRead` receives
the files alone. Call `refresh()` to request a fresh reading.

**Use `fileOf` for one name and `subdirectory` for a relative directory path.** The latter checks
each step and the resolved directory. A path through a symbolic link or a redirected directory
returns an empty path. `filesInTree()` scans matching files recursively for explicit searches.

## DocumentTransfer

Pass `Copy` or `Move` to `DocumentsFolder::transferFile` with a direct file and a destination
folder of the same kind. Pass a writable destination by reference so the call can create its
directory and start watching it. The name must be free. A move requires
a writable source. A cross-volume move copies the complete file before removing the source.

## DocumentsFolder defaultStorages

Return the application's default folders. The entries must outlive the browser. The browser checks
the list at startup and remembers disconnected defaults and the IDs used by restored tabs.

## DocumentsFolder createDirectoryIfMissing

Both overloads check write access and the identity of the folder before creating the directory
and any missing parents. They return true only when they create the directory.

**Check the error before writing.** If `createDirectoryIfMissing(error)` returns false with a
clear error, the directory already exists and is usable.

## DocumentsFolder createSubfolder

Both overloads create the parent directory if it is missing. `createSubfolder(name, error)`
returns true when it creates the named child. A false result with a clear error means the
child directory already exists.

`createSubfolder(error)` chooses a free name and returns it, or an empty string on failure.

## portableFilenameError

Check one proposed component, including any extension. An empty result means the name passes.
The check rejects empty names, dot entries, separators, forbidden characters, control characters,
trailing dots or spaces and Windows device names such as `CON.txt`. A directory's contents
and access rights are checked separately. Use `fileOf` to address an existing file.

## DocumentsFolder saveDocument

**Save into a storage through this function.** It checks that the storage permits writes and that
the path is a direct file in its directory, then calls the format's `writeDocument`.

## DocumentsFolder deleteFile

**The file moves to the Recycle Bin on Windows or Trash on Linux.** The storage must be writable
and the file must be directly inside it. A failed move leaves the file in place. Pass an error
code and an optional pointer to a wide string to receive platform details.

## DocumentsFolder detach

**A detached folder remains available to pages that hold it as their original source.** Its list
is empty and writes are disabled. The folder stops reporting directory changes.

## DocumentStorageView

**The folder prop identifies the storage a browser list displays.** The `primary` flag identifies
the main home view, which can also show items supplied by the application.

## DocumentsFolder templates

**Fill it before any page is built** - a home page shapes its New button from it.

## DocumentsFolder createFile

Returns the new file's name, or an empty string where nothing was written.

## DocumentsFolder validateFileStem

Rename and Save As pass the proposed filename without the extension. The default implementation
rejects an empty stem and checks the name with its extension using `portableFilenameError`.
An override can call `event.refuse(message)` to reject a name. The caller checks for conflicts.

## DocumentsFolder matchesTemplate

**Call it from isEdited**, so deleting an untouched new document asks no question. It reads the
file through readDocument and compares it with each template's document.

## DocumentsFolder readDocument

**Replace the node's whole content**, and leave the empty document there when the read fails. A
page opened on a file that has gone then comes up empty, not on the last page's work.

The node is a Dom node. Cast it to the type the tab schema states.

## DocumentsFolder renameFile

**It takes the file's path**, since the tiles can be rebuilt while the editor is up. A change of
capitals alone renames the file. The name it returns carries the extension, which pages and tiles
go by.

## documentInQuestionText

**Every question marks its subject through this.** The subject is one document's name, or a
count - "2 scripts".

## DocumentListViewMode

| List mode | Item layout | Button layout |
| --- | --- | --- |
| Large icons (`LargeIcons`) | A preview above a centered name that can wrap | IconTopCenter |
| List | Single-line names beside small icons, filling columns from top to bottom | IconLeft |
| Details | One item per row with aligned fields | IconLeft |
| Tiles | A name and description beside a larger icon, in as many equal columns as fit | IconLeft |

In List each column fits its longest name. The next column starts on the right.
For a standalone list in a `ScrollBox`, use `ScrollBars::Horizontal` in List and
`ScrollBars::Vertical` in the other modes.

In Tiles a storage shows its location. Files without a description show the saved file's
modification time and size. Details shows UTC modification times and byte counts for files,
or location and read-only status for storages. Narrow lists omit secondary columns.

The list chooses the tooltip fields for all rows, including rows where a value repeats
visible text. The name heads each tooltip. If no fields are hidden, the list omits the tooltip.

| Mode | File tooltip | Storage tooltip |
| --- | --- | --- |
| Large icons and List | Description, modification time and size | Location and access |
| Details | Description and hidden columns | Hidden columns |
| Tiles | Modification time and size | Access |

The description field applies to folders that supply a description reader. An empty value
appears as **No description** in that field. All modes share the results until the list is rebuilt.

## DocumentTile

A file's caption is its stem. List adds the extension for display. A subfolder keeps its
full name, including any dots.
Use `isSubfolder()` to distinguish a subfolder from a file and `storage()` for a storage tile.
Rename edits the caption in every view. The containing list sets the button layout.
Read `buttonLayout()` on the item to get the icon placement. Change the layout through
`setListViewMode()` on the list.

## DocumentsListBase

**Keep the folder alive for the lifetime of the list.** Pass it by reference after the creation
parameters. Call initializeTiles once in the derived constructor after the tile container is
ready. Pass a pointer to a StackPanel for a grouped list or omit it to use the view itself.

**Override addFileTile to supply a custom file tile.** The list builds storage and folder
tiles, connects the edit and menu handlers, and listens for folder changes. On a refresh it
restores the current file and selection by name. A call to selectFileNameAfterRebuild takes
precedence over that selection for the next rebuild.

Pass `DocumentListViewMode` at construction or call `setListViewMode`. The default is `LargeIcons`.
A change keeps the item controls and the selection. It raises one
`DocumentListViewModeChangeEvent` after updating the panel and items. Setting the current
mode again raises no event. During an in-place edit the last request waits for the editor
to close.

## IDocumentTiles

**Tiles are keyed by file name.** A rebuild builds every tile again and comes back to the file the
list was on. A list of another shape - groups, or tiles with no file behind them - uses the same
file names.

Pass a tile or any control inside it to `tileContaining(hit)` to get that tile. A null hit,
a group heading or a control outside the list returns `nullptr`. The selection stays unchanged.

## DocumentsList

Rename is offered only where the list is given a DocumentEditHandler.

## DocumentsBasePage

**Before a tab leaves the page, the browser asks hasUnsavedEdits.** On yes it offers Save, Discard
and Cancel, and Save calls saveEdits with that question's Save button as the initiator. A question
of the page's own then stands over the browser's.

## DocumentsBasePage pageAs

**A page answers for each type that identifies itself in its constructor.** DocumentsBasePage,
DocumentsHomePageBase and DocumentPage do this already. To look up a derived type such as
SearchPage, call `identifyPage(*this)` in the SearchPage constructor.

`DocumentsBasePage::pageAs<SearchPage>(tab.page())` returns a pointer to that page or
`nullptr` if the page is absent or does not identify itself as SearchPage. A const source
gives a pointer to a const page. The application can use Tag independently.

## DocumentsHomePageBase

**The derived page connects its tiles once**, from its constructor, through connectTiles. It builds
them with editHandler and menuHandler. Every command waits for that connection.

- View selects Large icons, List, Details or Tiles. The button shows the current view's icon.
  The menu opens with focus on the checked item. The browser saves separate choices for the
  storage list and file lists.
- New creates the file and opens its tile for renaming. When several templates are available,
  choose one from the New menu first.
- Add storage opens the properties dialog from the browser home. Properties opens it for the
  current storage tile. Name defaults to the folder name. Location can be typed or browsed, and
  Read-only states the storage's access.
- New folder or Ctrl+Shift+N creates a uniquely named folder and opens its name for editing.
- Inside a storage, Properties shows the current folder tile's path, access and modification
  time or opens the current document's properties.
- Use Copy to folder or Move to folder for a selection of files and folders. New folder creates
  a destination in the storage tree.
- Use Cut, Copy and Paste on the folder toolbar or press Ctrl+X, Ctrl+C and Ctrl+V.
  The arrows beside Cut and Copy open the move and copy pickers when space permits.
  Esc cancels a pending cut or drag.
- Drag items onto a folder in the list, sidebar, path bar or tabs. A drag moves within one
  storage and copies between storages. Ctrl requests a copy and Shift requests a move.
  A valid destination is highlighted. Hold over a collapsed sidebar folder for half a second to
  expand it. The action icon changes as Ctrl and Shift are pressed or released. An error icon
  alone means that the target cannot accept the drop. Alt and Ctrl+Shift cannot create a link.
- Drag with the right mouse button and release to choose Copy, Move or Cancel. Each transfer
  command shows the name or count of the dragged items and the destination folder name.
  The folder stays highlighted. The menu lists the requested action first and omits
  unavailable actions.
- Drag outside the window to transfer the selection through the desktop. Drop files from the
  file manager into the current list or onto a folder. Confirm an incoming move before the
  application removes the originals.
- Moving an open document or its parent folder preserves unsaved edits and updates tab history.
- Transfer confirmations and progress appear over the center of the receiving window.
  A conflict names the destination folder and the item.
- Keep both numbers the incoming item. Skip leaves the source in place. Replace removes the
  previous destination, including all its contents when it is a folder.
- Cancel stops work on the remaining items. Completed transfers stay at the destination.
- Delete on a storage disconnects it by default. You can also move its folder and contents to the
  Recycle Bin or Trash if it is writable and contains no other registered storage. A failed move
  keeps the storage connected.
- Delete moves documents and folders to the Recycle Bin or Trash. Restore them there. The browser
  asks once if the selection includes folders or edited documents. Folders include files the
  application does not show. An open tab inside a folder blocks deletion. A registered storage
  inside a folder blocks deletion and rename.
- Open acts on the current tile. A right mouse click makes the tile under the pointer current.
- Return, Space and a mouse double click open a tile. With Ctrl or Shift, the key selects instead.
- Middle-click a document or folder tile to open it in a background tab.

## DocumentsHomePage

**StorageTilesView supplies the entries on Home.** Inside a storage, DocumentsListBase lists
immediate subfolders followed by matching documents.

## DocumentPage

- Properties opens the application's panel for the open document. See DocumentPropertiesPanel.
- Save writes the page's file and says so beside the button.
- Save as writes under a new name and takes the tab there, leaving the original as it was.
- Save uses Save As when the page's file is read-only. Save As lists writable storages and
  the current folder when writable. Browse selects a folder inside a writable storage.
- A name already taken asks before replacing the file.
- A page with no file of its own answers no to canSaveEdits, and its Save works as Save as.

**A write makes the folder again first**, in case it was deleted. A failed write says so beside
what asked for it, and the leaving question stays up.

## DocumentPage hasUnsavedEdits

**It compares the document with the saved one, read afresh**, so a tab restored from settings
reports its unsaved edits too. A saved side that cannot be read counts as unsaved. A page whose
saved side is not its file overrides readSavedDocument.

## DocumentPage loadDocument

**The browser calls it when a tab arrives at a document page**, unless the tab was restored onto
it - its view state holds unsaved edits. It reads through readSavedDocument.

## DocumentPage setEditHistory

**Call it once, from the derived page's constructor.** The page then answers Undo, Redo and
GetEditHistoryEvent for that history. Its Undo and Redo buttons act on it wherever the focus is,
and a key inside a box still reaches the box.

- A script page names its CodeEditor, so keys and buttons walk the same steps.
- The theme page names the theme's own history, and its code boxes keep theirs.

## DocumentPropertiesTarget

The storage and file identify the document for the lifetime of the window. From a tile, `page`
is null. From the editor, `page` gives access to the document and its unsaved edits.

## DocumentPropertiesPanel

**General opens first.** It links to the file and its folder and shows the storage name, size
in bytes and last modification time in UTC. Size and time describe the saved file.

**The window opens at a preferred size of 524 by 380 design units.** Drag an edge to resize it.
General scrolls when the file properties need more room. Give each additional page a scroll box
if its contents can exceed the available space.

**The application can add tabs.** Derive a panel and return it from
DocumentsBrowserBase::createDocumentPropertiesPanel. Add each page to pageControl() and its
tab to tabStrip(). Use generalPage() to append controls to General in readProperties.

**Use readProperties to fill the controls.** Return false to cancel opening. Use the owner
control to report a read error.

**From the file list, Save is enabled only while there are unsaved changes.** Clicking outside
closes the window only when there are none. Override hasUnsavedEdits to return true while the
values differ from those loaded by readProperties. The default is false. Call propertiesChanged()
after each edit, including undo and redo, to refresh the Save button.

**Save calls writeProperties** after the browser checks write access. Return false to keep the
window open and use the Save button to report a write error. Cancel discards the edits.

**From an editor, apply changes as the user makes them.** Once readProperties has filled the
controls, connect their change handlers to the open page's undoable edits. Close leaves those
edits in the document. The editor's Save command writes the file.

**Read-only properties offer Close only.** Check storage.canWriteFile(file) before enabling
editing. Close skips writeProperties.

## DocumentsBrowserBase

**The sidebar tracks the current folder.** Its branches expand on demand. The Folders
button toggles the sidebar. Drag its divider to resize it. The browser remembers both settings.
Alt+Up selects the previous item in the parent folder. F5 refreshes the tree and lists.

**Each path segment has a menu.** Home lists storages. A folder lists its subfolders and files.
Renaming a folder updates the addresses of its descendants in tabs and history.

**Ctrl+L and Alt+D select the address.** Enter or a mouse click outside the editor opens an
edited address. If the address is invalid, the editor stays open. Escape cancels the edit.

`resolveAddress` accepts an address such as `/Storage2/Annual/Report.gsps`, a unique storage
name in place of the ID or an absolute filesystem path inside a registered storage. `/` opens Home.

**The folder is the one the page displays.** For a document, `storageFolder` returns its
parent folder. `documentPath` takes a folder and a relative name. `writableFolder` checks a
destination chosen on disk and returns null outside writable storage.

**A page holds its page data by reference**, so a tab that moves to another gets a new page, even
of the same kind.

## DocumentsBrowserBase documentFileOf

**It asks the disk**, since the folder's list waits for the directory watch. The path is empty for
storage pages, detached folders and documents whose files have gone. Rename also checks whether
the storage allows writes.

## DocumentsBrowser

- `HomePageType` - DocumentsHomePage, or another page derived from DocumentsHomePageBase.
- `DocumentPageType` - the application's own DocumentPage.

## DocumentsApplication

**Select DocumentPages in the application build.** List `DocumentPages` in `<target>.bricks.txt`
and import `ClaFi.Documents`. The build includes Browser and AppMenu. The common library provides
`ClaFi.Documents.Folder`, `ClaFi.Documents.List` and `ClaFi.Documents.TextFile` independently.

**The application hands its folder to run**, and the browser and every page take it from their
props. The name, the three config schemas and the main form's minimum and preferred sizes are
the application's. In the tab schema, the document's attribute has the document's own type.
