# AppTheme

The words that do not fit above a declaration.

## AppTheme

**A theme holds properties, a palette and a list of styles.** The application declares its
default theme. The editor saves and exports the full list, including styles outside the
application table.

## ThemeProperties

**The theme file stores requiredElements as an array of names** in the RequiredElements field
of the Properties section. The editor adds missing elements at the root. Removing a name from
the array leaves the style in place and enables deletion and renaming.
Each application checks the theme's styles against its own element table.

## WindowShadow

The fields follow Graphics::ShadowParams:

- `blur` - how far the shadow reaches past the window
- `offset` - which way the light falls
- `spread` - how much wider than the window the shadow starts
- `opacity` - how strong the shadow's color is

**Zero opacity or zero blur is no shadow**, and the window keeps no margins for one.

**The shadow is one of a control's sizes** - `ControlMetrics::shadow` - so a window casts the
shadow its root's style resolves to, in the color BakedColors::windowShadow answers. The built-in
theme states one on Any Window and a larger one on Dialog. A root given a WindowShadow property
keeps it through a theme switch, as it keeps any size it was given.

## MetricsField

One size of ControlMetrics, named so that a set of them can say which sizes a control was given
outright. `GrowIn` is `surfaceGrowInScale`, and the four `Shadow` fields are the shadow's.

## MetricsFields

**Every size a control's properties and setters stated.** A theme switch hands the control the
style's new value for every size not in it - see ControlMetrics copyFields. `every` names them
all, which is what a ControlMetrics given whole states.

## ControlMetrics band

**The width of the band a control draws along one of its edges**, over the frame and round the
corners there - see PaintEvent paintBand. It is apart from the border, which the focus ring
thickens. The edge and when the band shows are the control's, the color its Band rules' - see
PaintChannel:

- an open tab - the edge away from its page, as the tab opens
- a text box or a slider - the bottom edge, while it is in edit mode
- a callout, a message bar, a code block - the left edge, always

**The starter theme draws a tab's band and the edit mode's in the accent's values**, read as the
tab is selected and as the control is in edit mode, and a block's in its element's own color.

**The Tab, Text Box and Slider styles state twice the border's width**, Any Callout 4, and every
other style none.

## ControlMetrics restInset

**The resting inset pulls the fill and frame in from each edge.** The x value applies to the left
and right, and y to the top and bottom, in design units. Hover or keyboard focus brings both to
zero as the element becomes hot. The caption, icon, children and hit area keep their layout.

## ControlMetrics pressInset

**A press blends the current inset toward this pair.** Selection and hover indicators use their
own style's pair and follow their button's state. Each pair inherits independently through the
style chain and defaults to zero.

## ControlMetrics shadow

The shadow the control's window casts, read by FormBase for a form's root and left alone on every
other control. A style states it size by size - see StatedMetrics.

## StatedMetrics

**The sizes a style states, and nothing else.** Each field is an optional: one with a value is
stated and stands over the base's, one without is left to the chain. `applyTo` writes the stated
ones into a ControlMetrics and keeps the rest. The shadow's four numbers are stated one by one,
like any other size.

**A stated size is the style's whatever its value.** A radius of 0 stated on a style whose base
states 4 resolves to 0; a radius left out resolves to the base's 4.

## ThemeMetrics

**The sizes every style shares**, which no theme states: the border a control draws, the width a
focus ring thickens it to, and the room a tooltip keeps around its words where its style states
none.

## ControlStyle

**The color rules and the sizes one element wears, named, standing over its base's.** A theme
holds one for every element its controls wear, and as many more as it likes: a base the styles
of a kind stand over, or an application's own.

- `name` - what a control's handle is matched against, and what a file states the style under.
- `base` - the style whose rules and sizes this one takes first, by name. Empty for a style
  standing over none. In Themes, the element's parent is its base. Dropping an element on
  another element changes its base. Dropping it on Elements makes it a root.
- `standsOn` - what the element is painted on, for the editor's preview. Empty for a window root,
  which stands on the bare color of the mode.
- `seed` - the pigment the surface starts its hue from, where the hue of what it stands on is not
  wanted: the callouts and the found-text band. A rule naming a hue overrides the seed.
- `rules` - its own, applied over the base's as ThemeStyles resolvedRules says.
- `dropped` - the selectors of inherited rules it leaves out: a rule of any style up its chain
  whose inputs, and-inputs and channel match one of them is not applied to this style.
- `metrics` - the sizes it states, each over the base's - see ThemeStyles resolvedMetrics.

**One chain carries both.** A control takes its paint rules and its layout sizes from the same
style chain. A dropdown is a window with the surface of a section. Its Dropdown style inherits
from Any Window and states the surface rule for a section.

## RuleSelector

What names a rule apart from its effect - its inputs, its and-inputs and its channel. Two rules
with one selector are two steps on the same channel under the same conditions.

## ThemeStyles

**The styles a theme states, found by name.** `of` answers a style or nullptr; `add` appends one,
replacing a style of the same name; `chainOf` walks a style's bases up, stopping at a name the
theme lacks or has walked already; `resolvedRules` is what the paint path applies, and
`resolvedMetrics` what the layout reads.

`styles.chainOf(name)` follows `base`. `styles.backgroundChainOf(name)` follows `standsOn`.
Both start at the named style and stop before a missing or repeated style. Apply the
background chain in reverse order to paint the lowest background first.

## ThemeStyles resolvedRules

**A base's rules apply first, and a style's own adjust what they left** - within each channel, in
two groups: the chain's resting rules, root first, then its state rules, root first. A surface is
established before a state modifies it, so a style's own resting rule lands before a base's Hot,
and a style's own Hot lands after a base's. A rule a style further down the chain has dropped is
left out.

Baked, the list stands flat: PaintEvent applies a control's own rules and then the one list its
element resolved to.

`ThemeStyles::dropLevel(chain, level, rule)` returns the first level whose selector drops
the rule. The search starts with the requested style at zero and stops before the rule's own
level. An empty optional means the rule applies.

## ThemeStyles resolvedMetrics

**A size is the nearest statement down the chain.** The chain is walked root first, each style
writing the sizes it states over what stands - so a style's own statement wins, then its base's,
and a size nobody states is ControlMetrics's default. There is no dropping: a style that disagrees
with its base states the size.

**A field keeps the nearest style that states it, even when the value equals its base's.**
Pass `&sources` as the second argument. Each entry in `MetricSources` borrows a style pointer
from the table. Level zero is the requested style. A null pointer indicates a default.
`resolveControlMetrics` also sets `adjusted` when an element rule sets any part of the field.

The element can impose further constraints on the resolved sizes. See resolveControlMetrics.

## StyleMetrics

**The order comes from the application element table.** A control, its CreateParams, a form
or an event reads the sizes with `styleMetrics(index)`. The same index selects the
element's BakedRules. Keep the table alive while using either result.

## BaseElements

**The styles the framework's own styles stand over**, by name:

- AnyElement - every style stands over it, through one of the next two.
- AnyWindow - what the window roots take: the frame, the shadow, and the secondary window's
  sizes. Anything wearing Dialog, Menu, Tooltip or Dropdown takes it wherever it stands, a mockup
  inside a page included; Dialog restates the primary window's radius, padding and shadow.
- AnyNonWindow - what every other style takes. The focus ring lives here: its rules read Current
  and write the Stroke. So does the edit mode's band: its rule reads Edit and writes the Band.
- AnyButton - what Button and ToolButton share: the Selected, Hot and Pressed surfaces, and a
  button's sizes.
- AnyIndicator - what the selection and hover indicators share, their on color and the mark's
  sizes included.
- AnyCallout - the five callouts' surface, band and sizes; each callout states its seed alone.
- DoDont - the base for Do and Dont in the SeeDocs article theme.

**The ring's weight is the control's current**, whatever color the rules gave the stroke. That
factor thickens the border toward ThemeMetrics::FocusedBorder, in paint only, and holds the frame
out of the surface grow-in. A control drawing an indicator in the ring's place takes that share
off - see AdjustPaintEvent replaceRing.

A line drawn through `strokeRgbOn`, such as a grid cell's or a divider's, reads the list and
nothing of the weight.

The accent's values are written into the ring's rules, so a theme that moves Accent edits them
too.

## BakedColors windowShadow

The color comes from the root's Shadow rules, in this order:

- the rules of the element the root wears, if it wears one
- Any Window's
- the shared ones, if it wears an element

A window's only state is its focus, so a rule reading only other inputs never applies.

**The rules start from black in the hue of the window's stroke.** A rule raising saturation tints
the shadow toward that hue, and a rule naming a hue tints it toward its own.

**A shadow is read at the dark end, whatever the lightness.** Elevation here is lightness: `{}` is
plain black, and one rule gives one shadow in both modes.

**A shadow has no floor.** The floor lifts the theme's own surfaces, and a shadow falls on what is
behind the window.

## themePathOf

**Settings keeps a virtual path for the selected theme.** Each path has a root and a name.

- `App/Default` names the application's declared default regardless of its caption.
- `App/Ocean` names an additional theme registered by the application as `Ocean`.
- `User/Ocean` names `Ocean.clafitheme` in the shared theme folder.

The config stores the color mode beside the path. See ThemesManager and connectAppThemes.

## k_defaultThemePath

The Settings path of the declared default. The application wears that theme when the stored
path cannot be resolved.

## ThemeColors

**Accent and Spot are palette fields.** Each stores a ColorEffect. A control style named Accent
or Spot has its own rules and sizes and leaves the palette field unchanged.

**The mode belongs to the user, not to the theme.** The dark mode floor lets one design read right
at both ends. The config keeps the mode beside the theme's path - see applyColorMode.

`bake` and `rootSurface` are handed the mode they read a theme at.

## ColorRuleValue FromNormalized

**The position is the value stored in the theme.** Pass the operation and its normalized
position. Converting an offset to a distance and back can round this position.

## Lightness

`lightnessOf(mode)` gives the mode's position between dark and light. `colorModeOf` gives the
nearest mode. `lightnessOf(elevation, mode)` gives the HSL lightness at an elevation, and
`elevationOf` maps that channel back to elevation.

A control's lightness is PaintEvent::lightness, inherited from the control above. A control that
knows better states its own through AdjustPaintEvent::setLightness.

**Contrast closes as the mode crosses 0.5.** At that point every elevation maps to the same HSL
lightness.

## k_lightnessShareAtHalfElevation

**The elevation axis bends toward white between its ends.** Elevation 0 and 1 land where they would
on a straight axis, and elevation 0.5 lands this share of the way up the lightness range - from
the floor in dark mode, from black in light mode. The middle of the axis is lighter in both modes.

With `m` this share and `e` the elevation turned toward the mode - 0 at the darker end of the
range - the share of the range an elevation lands on is

    m e / (m e + (1 - m) (1 - e))

`elevationOf` is the same weighting with `m` and `1 - m` swapped, so the two stay exact inverses.

**A step near the darker end grows and one near white shrinks.** An offset moves the lightness
`m / (1 - m)` times its size at the darker end and `(1 - m) / m` times at white. On a dark page the
first steps above it spread apart; on a light page they draw together.

**Everything a theme states as an elevation lands on the bent axis** - Offsets, Scales and Sets
alike, so an accent set to an elevation is lighter in both modes. Saturations keep a straight axis.

## ThemeColors darkModeFloor

**At the dark end the elevation axis runs from the floor to white.** An elevation's lightness
becomes `floor + (1 - floor) * share`, the share being the one the bent axis gives - see
k_lightnessShareAtHalfElevation. `elevationOf` stays the inverse, and each step a theme states
shrinks by `1 - floor`.

**The floor is taken by `1 - lightness`.** Light mode keeps its axis, and a crossing between the
modes fades the floor.

**Every elevation a theme states is lifted**, text included. A check, a caret, a focus ring and
accented text rise with the surfaces around them.

- Ink on a dark page still reaches white.
- An ink set low, such as the one over a check mark, lands on the floor.
- A faint grade and the disabled fade land on the lifted surface they are drawn on.
- Over a light surface the floor stops the ink ladder short - see lightGradeOf.

**A window root sets its surface's elevation outright**, and a Set lands on the lifted axis. The
bare color a form starts from is at the pole, so an Offset there would start from black.

**The floor lies below 1.** At 1 `elevationOf` divides by zero. The Themes app's slider
stops at 0.5.

## BakedValue

**What a theme becomes so that two themes have a half way.** A theme's rule states one operation
per channel. A baked channel holds all three at once:

- `offset` - a net move in elevations, 0 for none
- `multiplier` - a net scale, 1 for none
- `setTarget` and `setPull` - an absolute elevation and how far a value is pulled to it, a pull of
  0 for none

BakedHue is the same pair for a hue: `hue` with `setPull`. A pigment resolves to its hue as the
theme is baked.

**`movedOnAxis` runs Scale, then Offset, then Set.** `applyToLightness` crosses to the elevation
axis once and back around it, and `applyToSaturation` runs it on the saturation itself.

## blend

**Two themes that agree on a rule leave it still** at every factor of the crossing.

- `offset`, `multiplier` and `setPull` cross in a straight line.
- `setTarget` and `hue` cross as a mean weighted by the two pulls. A hue takes the short way around
  the wheel.
- Two rule lists cross rule by rule when both read the same inputs and write the same channels, in
  one order. Lists that differ in any of that take the destination's.

## PaintChannel

**Each channel starts from a color of its own**, which the rules writing it then move:

- Surface - the surface the control stands on, in its element's seed hue where its style
  states one - see ControlStyle
- Stroke and Band - the control's own surface, as its Surface rules left it
- Text - the ink the control inherits, in its surface's hue while no rule names one
- Shadow - the shadow it inherits, in the stroke's hue while no rule names one

**A stroke or a band shows as far as its rules reach.** A control whose rules write no Band draws
none, whatever width its style states - see ControlMetrics band.

## ElementIndex

**An index belongs to one ElementTable.** Use the same index to read an element's baked rules
and resolved sizes. Zero is a valid index. An empty OptionalElementIndex means no style.
Store the token in a theme file. An index can change when a different set of bricks is selected.

## ControlIndices

**The application resolves shared indices once.** A control, its CreateParams and its events
can read them through `indices()`. For example, `event.setColorRules(event.indices().toolButton)`
selects the tool button rules for a paint pass. Resolve other identifiers through the same
application's ElementTable.

## ElementId

**The token identifies the element.** Import `ClaFi.Core.AppTheme_Elements` for common
identifiers such as `Elements::Button`. For an application style, declare an identifier such as
`constexpr ElementId k_badge{ L"Badge" }`. Pass it to a RichControl at construction or to
setStyle. The control stores the index from its application's table.

## ElementDeclarations

**Each element has one owner.** The application checks all declarations before it resolves
requirements. A group can require an element declared by a later group.

- `provided` lists ElementDescriptors. An ElementId alone selects the Standard metrics rule.
- `required` names elements the owner uses. Several owners can require the same element.
- `local` reserves indices for styles supplied by the application, such as a preview.

Keep the owner and token strings alive until the application constructs its table.

## ElementRegistration

**The table owns the registration.** `owner` names the group that declares the element.
`index` locates it in this application. `requiredBy` lists each group that needs the theme
style once, including a group that provides it. A local binding has an empty list.

## ElementTable

**Indices stay fixed across theme changes.** Use `appContext().elements().indexOf(id)` to
resolve an identifier. A different application can assign the same token a different index.

The table owns its tokens. Use `styleName(index)` for one entry or `styleNames()` for all
entries in index order. An empty name marks a local binding. `findStyle(name)` returns an
empty optional for a local binding or a name outside the table.

Use `registrationOf(id)` for the owner, index and groups that require the style.
`themeRequirements()` lists each style provided or required by the application and its
selected bricks once. Local bindings add no requirement. See themeSubset.

## AppElementNames

A view of style names. A view returned by an ElementTable lasts as long as that table.

## ElementDescriptor

The token names the style in a theme. The metrics rule sets any constraints that apply after
the style inherits its sizes.

## ElementMetricsRule

- Standard uses the sizes resolved from the style and its bases.
- FixedSquare sets both dimensions and their maxima to the minimum width.
- SquareMinimum sets the minimum height to the minimum width.
- TooltipPadding uses the tooltip's own padding or ThemeMetrics::TooltipPadding.

## BakedColors effectOf

**Pass InkColor::Accent or InkColor::Spot.** The two effects are also available directly as
`accent` and `spot`. They blend independently of the control rules during a theme change.

## BakedColors pigmentHsl

**The hue is the theme's and the tone is the ink's.** The hue comes off the theme's harmony as the
theme is baked. InkWell states the tone once for each side of the theme.

A lightness between the sides is drawn between the two tones, so a yellow that stays yellow on both
sides stays yellow between them.

## BakedElementRules

`BakedElementRules::firstRestingRule(channel)` returns the first resolved rule for that
channel with both input lists empty, or null. The pointer refers to the resolved list.

**An element as the paint path reads it**: its chain resolved into one list, the rules of its own
style on their own, and its seed. The band resolvers raise a selection over a found band by
applying the found band's list and then the selection's own rules, so what the two chains share
is applied once. An element the theme states no set for holds nothing and paints nothing.

## ControlPaintContext foundTextRgb

**The band behind what a search has found**, seeded with Yellow - see ControlStyle.
ControlPaintContext::foundTextRgb resolves it, raised by the inputs of the control drawing it, as
the selection band is.

**Where a selection covers a match**, ControlPaintContext::selectedFoundRgb raises the selection
over the found band. It applies FoundText's rules, then SelectedText's, then the shared ones once.

- A SelectedText rule naming a hue replaces the seed there. The built-in one names Palette 2.
- The saturation and lift FoundText gave stay under the selection's offsets.
