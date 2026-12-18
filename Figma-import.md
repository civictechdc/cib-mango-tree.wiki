# Updating the GUI from Figma

The Figma library is the source for GUI colors and screen layout. The app does not read Figma, and it does not read the map. It imports `src/cibmangotree/gui/theme.py`.

The map is `ux/figma-map.md`. It has two tables:

- **Colors** maps each Figma color variable to a `GuiColors` field.
- **Screens** maps each frame on the page **Updated Screens Only** to a Python file under `src/cibmangotree/gui/`.

The library link is at the top of that file.

## Preparing the Figma frames

Each frame listed in the **Screens** table should contain only the elements that depict the UI. Keep frame content clean:

- Keep only the components, instances, and layers that show or diagram the screen layout.
- Remove anything that is not part of the UI: design notes, callouts, arrows, redlines, specification text, sticky notes, comments, reference screenshots, and unused or hidden layers.

The update reads everything inside a frame as part of the UI, so extraneous elements can produce an incorrect screen update.

## Before you start

Connect the MCP server named **figma** (`https://mcp.figma.com/mcp`).

Sign in as **cibmt_designer1** (`cibmangotree@gmail.com`), on the **Full** seat of the **CIB-MangoTree** Professional team. A View seat allows 20 reads a month and stops the update. If `figma` is not connected, or the account is not that Full seat, stop. Do not guess hexes.

The agent instructions are three files on the machine that runs the update:

- `.cursor/skills/figma-colors/SKILL.md`
- `.cursor/skills/figma-screens/SKILL.md`
- `.cursor/skills/figma-sync/SKILL.md`

Those files are gitignored. A fresh clone does not include them. This page is the procedure those files follow.

Run the update in Agent mode. Review the diff before you commit.

## Which update to run

| You want | Ask for | Skill |
| --- | --- | --- |
| Colors only | "Update theme colors from the Figma file." | `figma-colors` |
| The page background, header, and footer | "Update the page background, header, and footer from Figma." | `figma-screens`, shell only |
| One screen | "Update the Map Columns screen from Figma." Name the frame. | `figma-screens`, that frame only |
| Colors and screens, or "update the GUI from Figma" | "Update the GUI from Figma." | `figma-sync` |

`figma-sync` runs the color skill to completion, then the screen skill. A screen pass uses the `GuiColors` hexes the color pass just wrote.

Naming one frame or only the shell limits the screen skill to that part. It does not walk the rest of the Screens table.

## Color update

`figma-colors` reads the live color variables from the file linked in `ux/figma-map.md`.

It updates:

1. The **Colors** table only. It leaves the **Screens** table alone.
2. The matching `GuiColors` fields in `theme.py`.
3. The assertions in `src/cibmangotree/gui/tests/test_theme.py`.

It leaves every other constant in `theme.py` as it is. It does not edit pages, components, or dashboards.

One row per Figma color variable. A shared hex still gets its own row. The name is the role. A Figma `/` or `-` becomes `_` in Python. Drop a leading `var(--` and the closing `)`. Names that already exist stay as they are. `var(--q-primary)` stays `brand_primary`.

These fields have no Figma variable. Leave their hexes as they are: `brand_cancel`, `brand_progress`, `status_warning`, `chart_highlight`, `chart_line`, `chart_border`, `chart_shadow`, and the tab10 palette.

`grey` and `red` are Quasar slot names on the toggle. Leave them off the Colors table.

A field registered by `GuiPage._setup_colors()` changes the running app when its hex changes. A new field changes a screen only after that screen uses the field. Putting the new field on a screen is a screen update.

Before you commit a color update, check:

- The Colors table has one row per Figma color variable.
- Every mapped `theme.py` hex matches Figma.
- `test_theme.py` asserts the same hexes.
- The no-Figma fields above are unchanged.
- No file under `pages/`, `components/`, or `dashboards/` changed.
- Every constant outside `GuiColors` is unchanged.

## Screen update

`figma-screens` reads the live frames from the file linked in `ux/figma-map.md`.

**Shell.** The shared page background, header, and footer.

1. Read the frames on **Updated Screens Only** and the Footer component those frames use.
2. Write the page background, header, and footer in `src/cibmangotree/gui/base.py`.
3. Put colors, type, spacing, and radius in `ux/figma-map.md`, then in `theme.py`. Use those constants in `base.py`.
4. Leave every file under `pages/`, `components/`, and `dashboards/` alone.

**Screens.** Each row in the **Screens** table.

1. Read that frame.
2. Edit the Python file named in the row.
3. Put new colors, type, spacing, and radius in `ux/figma-map.md`, then in `theme.py`. Put the layout in the Python file.
4. Leave `base.py` alone. The shell pass owns it.

Several rows can name the same Python file. Logo options and extra dashboard sizes are the same file. Read each of those frames, then update that file once.

A screen pass adds layout, type, spacing, and radius constants by hand. It leaves constants the current frame does not change. It does not replace `GuiColors` hexes. If a frame's color variable disagrees with `GuiColors`, stop and run the color skill for that variable.

Two fills on frame **01 Welcome** are not color variables: the Delete button `#ebe7e0` (`color_button_muted`) and the selected project row `#d8e5f5` (`color_row_selected`). Frame **11a Manage Analyses** and the **05 Map Columns** table use `#fefefe` (`color_dialog_surface`). Those notes live in `ux/figma-map.md`.

## theme.py

`theme.py` holds the constants GUI modules import. The color skill updates `GuiColors` hexes only. Layout, type, spacing, radius, and CSS constants are written by hand.

Keep both of these:

- `CSS_ACCENT_BUTTON_LABEL` in `theme.py`
- the `ui.add_css` call in `GuiPage._apply_page_chrome` in `base.py`

That rule sets filled accent and warning buttons, and warning toasts, to `color_text_default` inside `@layer theme`. Quasar paints those labels white with `!important` in a layer that beats a normal style. `primary` and `secondary` keep light text. A Figma pass keeps this block. Figma has no toast style.

When a mapped hex changes, update `src/cibmangotree/gui/tests/test_theme.py`.

## Quasar color slots

Quasar widgets take a slot name on `color=`, not a hex. `GuiPage._setup_colors()` registers the slots.

Slots the app overrides: `primary`, `secondary`, `accent`, `dark`, `positive`, `negative`, `warning`, `info`. Custom slots: `cancel`, `brand-progress`. `grey` and `red` work without registration.

A hex passed to `color=` paints the background only. The label does not follow the slot.

## Style constants

Pages, components, and dashboards import named constants from `theme.py` for `.classes()`, `.style()`, and `.props()`. The `gui-styles` pre-commit hook rejects string literals in those calls. Quasar `color=` slot names are allowed.

Add a missing Figma value to `ux/figma-map.md` first, then add the constant in `theme.py`, then use the constant.