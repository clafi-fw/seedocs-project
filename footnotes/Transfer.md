# Transfer

The words that do not fit above a declaration.

## StandardFormat

**A paste asks for Text, Picture or Files.** The array k_standardFormats lists them in that
order. The platform chooses a format it can read. See Offer::platformFormat.

**A clipboard viewer lists the platform formats instead** - CF_UNICODETEXT beside CF_TEXT - and
reads each as it is.

## Format

`Transfer::findFormat(formats, format)` returns the first exact match, or null. Passing a
name instead searches custom formats with that spelling and case. The pointer is valid
while the list remains alive and unchanged. Use `Offer::findFormatMatch` to include conversions.

Use `Format::Of` for standard formats and `Format::Custom` for named formats.
`ByteCodecTable` maps formats to their encoders and decoders. `ConversionTable` lists
the conversions between formats.

- A registered format keeps the name it was declared with, and each platform spells it from that.
- Any other format goes by its platform name, CF_UNICODETEXT and the like, so a viewer can list
  and read it.

## FormatMatch

**List accepted formats in preference order.** `Offer::findFormatMatch` checks the offer.
`Clipboard::findFormatMatch` checks the current clipboard offer. Both return the first match
or `std::nullopt` without reading the content.

For each requested format, a direct match takes priority over a single registered conversion.
A conversion to an earlier choice takes priority over a direct match for a later choice.

Pass the match to `Offer::readMatchedPayload`. It reads `sourceFormat` and converts the payload to
`targetFormat` if the formats differ.

## ConversionTable

`ConversionTable::instance().directTargetFormats(sourceFormat)` lists the targets of direct
conversions in registration order. Register a separate converter for a multi-step conversion.

Read outward, it says what a Source advertises beyond what it holds. Read inward, it says what an
Offer can satisfy.

**Fill it by calling registerConversion**, never at static initialization. A static library drops
a translation unit nothing references, so the table would be full in some builds and empty in
others.

## ClipboardChangeEvent

It carries nothing, because neither display server says more. Ask the clipboard what it holds when
the event arrives.

- **Windows** raises it whichever window is in front, once the change has been read. A change that
  cannot be read after a few quick attempts is read a second later and announced then. Until then
  Clipboard::offer answers the previous reading, not an empty clipboard.
- **Wayland** tells only the client holding the keyboard focus, and tells a client again as it
  takes the focus. An unfocused window may not read the selection either.

**A clipboard watcher on Wayland** sets `watchesClipboard` in WaylandPlatform::Params. Where the
compositor offers a clipboard manager's channel, the focus then does not matter. Mutter offers
none.

## ByteCodecTable

Call `registerByteCodec<F>()` during application setup. The format must satisfy
`HasByteCodec`. Its `toBytes` function returns a byte string. Its `fromBytes` function
returns `F::Content` or `std::optional<F::Content>`. An empty optional rejects the input
and produces an empty payload.

`ByteCodecTable::instance().registeredFormats()` lists formats in registration order.
`ByteCodecTable::instance().find(format)` returns a pointer to the registered `ByteCodec`
or null. For an unregistered custom format, `toBytes` and `fromBytes` pass the raw bytes
through as a `std::string`. The platform handles standard formats.

## Source

Handed to Clipboard::set by a copy or a cut. It holds content by framework format, and nothing of
how a platform spells it.

**Capture is eager**: the content goes in at the copy or cut, since a cut leaves nothing to read
back later. Conversion waits for the first paste that asks for it.

**Moved, never copied**: a package can hold a whole document selection.

## Offer

**A read blocks** while the content is fetched from whoever owns the selection. To learn what is
available, call `Offer::findFormatMatch` or `Clipboard::findFormatMatch`.

For a custom format, `readCustomPayload(format)` calls `readBytes` once. It passes nonempty
data to `fromBytes` and returns an empty payload for an empty read. The platform handles
native formats separately.

**platformFormat chooses a native format.** The selection depends on the platform.

- Windows - Text from CF_UNICODETEXT, which Windows synthesises from CF_TEXT, so it is there
  whenever text is. A Picture from PNG or image/png, else CF_DIBV5, else CF_DIB, else CF_BITMAP.
- Wayland - Text from text/plain;charset=utf-8, text/plain or UTF8_STRING. A Picture from
  image/png, else image/bmp.

**CF_BITMAP is a GDI handle.** read decodes it into a picture, readBytes answers no bytes, and
readHandle answers the handle.

This process's own copy is listed under the names the platform places it under - CF_UNICODETEXT
and CF_DIB, or text/plain;charset=utf-8 and image/bmp.

## PlainText

The content is a wide string with LF line endings. Rich text has its own registered formats.

## FileList

**Use absolute paths to local files or folders.** Source::add takes a FileSelection. Read it
with `Transfer::readContent<Transfer::FileList>(offer)`. The receiving application checks
access and handles name conflicts.

- Windows uses Unicode CF_HDROP and Preferred DropEffect.
- Wayland uses text/uri-list with x-special/gnome-copied-files and application/x-kde-cutselection.
  A remote URI makes the selection invalid.

## FileSelection

**The cut flag requests a move.** Copying the list to the clipboard leaves the originals in place.
Check Clipboard::generation before clearing a completed cut so a later copy stays on the clipboard.

## Operation

**FileOperations::transfer runs on the calling thread.** Supply the full source and target paths.
A copy stages the result in the destination folder. A move tries a rename when the name is free.
Across volumes, the operation copies the item before it removes the source.

Set Progress::cancel to stop a pending copy. Result::published means the destination is complete.
Result::moved means the source was removed. Check Result::error for a failure in either step or
during cleanup. Result::failedPath identifies the affected path.

## moveToTrash

**Use a normalized absolute path to a regular file or folder.** The operation rejects roots,
symbolic links and paths through links. It moves the item to the Recycle Bin on Windows or
Trash on Linux. A folder moves as a unit with all its contents.

The call returns false and sets the error code if the system cannot recycle the item. The
original stays in place. Pass a pointer to a wide string for additional platform details.
If the string is empty, use `errorDescription(error)`.

## Picture

A Graphics::Bitmap, decoded from the format that serves it - a PNG by Graphics::decodePng, a DIB or
BMP by Graphics::decodeDib. A reader takes pixels, never a header.

**Reading only.** A Picture placed in a Source goes out with no bytes, under CF_DIB or image/bmp.

## Clipboard

One object per process, owned by the platform. A control reaches it through
FormContext::clipboard, the core through Platform::clipboard.

**A copy is a standing offer this process serves.** The package is kept here and read when
somebody pastes, so it lives until another application takes the selection.

- On Win32 the package is written onto the clipboard when the clipboard object is destroyed, if
  this process still owns the selection. A copy outlives the process.
- On Wayland the offer ends with the process. A cut loses its content there unless a clipboard
  manager took a copy.

## Format::Kind

- `Standard` - one of StandardFormat, read with standard(). Each platform spells it in formats of
  its own.
- `Custom` - a format known by its name, read with name(): a registered format or a platform's
  own.
