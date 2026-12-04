# NeedContext

A lightweight, zero-dependency JavaScript library for creating context menus that are filterable by typing, with support for nested submenus, keyboard navigation, compact icon rows, multi-item picking, and drag-to-reorder.

## Features

- **Type-to-filter**: Start typing while any menu or submenu is open to filter items in real time.
- **Static & async submenus**: Nest menus arbitrarily deep with `items` or sync/async `get_items()`.
- **Full keyboard support**: Arrow navigation, `Enter` (with `Shift`/`Ctrl`/`Alt` modifiers), `Backspace` to go back, and `Escape` to dismiss.
- **Flexible positioning**: Open at a mouse event, anchored to a DOM element, at explicit coordinates, or centered in the viewport — automatically clamped to stay on screen.
- **Rich item support**: Icons (text or DOM nodes), lazy-loaded images, separators, tooltips, bold/highlighted rows, and per-icon actions.
- **Interaction modes**: Multi-pick (`picker_mode`), middle-click removal (`middle_action_remove`), compact icon bar (`compact`), drag-to-reorder (`on_drag`), `autohide`, and `autoclick`.

## Setup

Include `needcontext.js` in your page and call `NeedContext.init()` during startup (after adjusting any layout defaults if desired):

```html
<script src="needcontext.js"></script>
<script>
  NeedContext.init()
</script>
```

> Calling `NeedContext.init()` multiple times is safe; if omitted, `NeedContext.show()` will initialize automatically on first use.

## Quick Start

```javascript
NeedContext.init()

let items = [
  {
    text: "Action 1",
    info: "Tooltip shown on hover",
    action: (e) => {
      console.log("Action 1 triggered")
    },
  },
  {
    text: "Action 2",
    icon: "⚡",
    action: (e) => {
      console.log("Left click / Enter")
    },
    shift_action: (e) => {
      console.log("Shift + click / Shift + Enter")
    },
    middle_action: (e) => {
      console.log("Middle click")
    },
    context_action: (e) => {
      console.log("Right click")
    },
  },
  {separator: true},
  {
    text: "Submenu",
    items: [
      {
        text: "Child 1",
        action: () => console.log("Child 1"),
      },
      {
        text: "Dynamic Submenu",
        get_items: async () => {
          return [
            {text: "Loaded Item", action: () => console.log("Loaded")},
          ]
        },
      },
    ],
  },
]

// Show at mouse event coordinates
document.querySelector("#button1").addEventListener("click", (e) => {
  NeedContext.show({e, items, title: "Actions"})
})

// Show anchored to an element
document.querySelector("#button2").addEventListener("click", function () {
  NeedContext.show({element: this, items, expand: true, margin: 4})
})

// Show at explicit coordinates (omit x/y/e/element to center horizontally)
NeedContext.show({x: 100, y: 200, items})

// Check if a menu is currently open
if (NeedContext.open) {
  console.log("Menu is open right now")
}

// Optional global hooks
NeedContext.after_show = () => {
  console.log("Menu is now open")
}

NeedContext.after_hide = () => {
  console.log("Menu is now hidden")
}
```

## API

| Method / Property | Description |
| --- | --- |
| `NeedContext.init()` | Injects default styles and binds global event listeners. |
| `NeedContext.show(options)` | Opens the menu with the given options (see below). |
| `NeedContext.hide(e)` | Closes the menu if open and runs `after_hide`. |
| `NeedContext.go_back()` | Returns to the previous submenu layer. |
| `NeedContext.clear_filter()` | Clears the active filter text and restores all items. |
| `NeedContext.start_autohide(delay)` | Reconfigures the `autohide` delay in milliseconds. |
| `NeedContext.start_autoclick(delay)` | Reconfigures the `autoclick` delay in milliseconds. |
| `NeedContext.open` | Boolean indicating whether the menu is currently open. |

## `NeedContext.show(options)` Options

### Positioning & Sizing

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `items` | `Array` | *(required)* | Array of item objects to render. |
| `e` | `MouseEvent` | — | Positions the menu at `e.clientX`, `e.clientY`. |
| `element` | `Element` | — | Positions the menu at the element's top-left corner (`rect.left`, `rect.top + margin`). |
| `x`, `y` | `number` | — | Explicit viewport coordinates. If neither `e`, `element`, nor `x`/`y` are given, the menu opens centered horizontally at `NeedContext.center_top`. |
| `margin` | `number` | `0` | Vertical offset (px) applied when using `element`. |
| `expand` | `boolean` | `false` | When used with `element`, sets the menu's `min-width` to match `element.clientWidth`. |

### Header, Selection & Modes

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `title` | `string` | — | Optional title bar text (hidden in `compact` mode). |
| `title_icon` | `string \| Node` | — | Optional icon rendered inside `.needcontext-title-icon` next to the title. |
| `title_number` | `boolean` | `false` | Displays the item count `(N)` in the title (excluding separators and `fake` items). |
| `index` | `number` | `0` | Initial selected item index (among normal items; overrides `item.selected`). |
| `compact` | `boolean` | `false` | Displays the menu as a wrapping row of icons only (skips items without `icon`; shows `text` and `info` as tooltips). |
| `picker_mode` | `boolean` | `false` | Keeps the menu open as items are triggered, crossing out picked items until every item in the current layer is picked. |
| `middle_action_remove` | `boolean` | `false` | Middle-clicking an item with `middle_action` removes it from the open menu instead of closing the menu. |
| `autohide` | `boolean` | `false` | Automatically hides the menu after the cursor moves away from the menu container. |
| `autoclick` | `boolean` | `false` | Automatically triggers an item or the Back button after hovering over it for `NeedContext.autoclick_delay` ms. |

### Per-Menu Callbacks

| Option | Signature | Description |
| --- | --- | --- |
| `on_drag` | `(start_index, end_index) => void` | Enables drag-and-drop reordering of items and runs when an item is moved to a new position. |
| `after_hide` | `(e) => void` | Runs after the menu hides (in addition to `NeedContext.after_hide`). |
| `after_dismiss` | `(e) => void` | Runs after the menu is dismissed by clicking outside or pressing `Escape`. |
| `after_action` | `(e) => void` | Runs after a primary `action`. |
| `after_shift_action` | `(e) => void` | Runs after a `shift_action`. |
| `after_ctrl_action` | `(e) => void` | Runs after a `ctrl_action`. |
| `after_alt_action` | `(e) => void` | Runs after an `alt_action`. |
| `after_middle_action` | `(e) => void` | Runs after a `middle_action`. |
| `after_context_action` | `(e) => void` | Runs after a `context_action`. |

## Item Properties

### Display & Metadata

| Property | Type | Description |
| --- | --- | --- |
| `text` | `string` | Item label (also used for type-to-filter matching). |
| `info` | `string` | Tooltip (`title` attribute) shown on hover. |
| `icon` | `string \| Node` | Icon rendered before `text` inside `.needcontext-icon`. |
| `image` | `string` | Image URL rendered as a lazy-loaded `.needcontext-image` (hidden automatically if it fails to load). |
| `separator` | `boolean` | Renders a horizontal divider line instead of a normal item. |
| `bold` | `boolean` | Displays the item in bold text. |
| `highlight` | `boolean` | Adds a rounded border highlight around the item. |
| `selected` | `boolean` | Marks the item as initially selected when `options.index` is not specified. |
| `fake` | `boolean` | Excludes the item from the count displayed by `title_number`. |

### Actions & Submenus

| Property | Type | Description |
| --- | --- | --- |
| `action` | `(e) => void` | Primary action triggered on left click or `Enter`. |
| `direct_action` | `(e) => void` | Triggered directly inside a DOM `click` event (useful for APIs requiring a synchronous click user gesture) or on `Enter`. |
| `icon_action` | `(e, icon_el) => void` | Triggered when clicking the item's `.needcontext-icon` without firing `action` or closing the menu. |
| `shift_action` | `(e) => void` | Triggered on `Shift + Click` or `Shift + Enter`. |
| `ctrl_action` | `(e) => void` | Triggered on `Ctrl + Click` or `Ctrl + Enter`. |
| `alt_action` | `(e) => void` | Triggered on `Alt + Click` or `Alt + Enter`. |
| `middle_action` | `(e) => void` | Triggered on middle click. |
| `context_action` | `(e) => void` | Triggered on right click. |
| `items` | `Array` | Static array of child items to open as a submenu. |
| `get_items` | `() => Array \| Promise<Array>` | Sync or async function returning child items for a dynamic submenu. |
| `direct` | `boolean` | When set on the sole item of a submenu, executes its `action` immediately instead of opening a single-item submenu. |

## Keyboard Navigation & Filtering

- **Type any characters** while the menu is open to filter visible items. Matching is case-insensitive, ignores spaces, and ignores `-` and `:` unless explicitly typed. Click the filter banner at the top (or press `Backspace`) to clear.
- **`ArrowDown` / `ArrowRight`**: Move selection to the next visible item (wraps around).
- **`ArrowUp` / `ArrowLeft`**: Move selection to the previous visible item (wraps around).
- **`Enter`**: Trigger the selected item or open its submenu. Hold `Shift`, `Ctrl`, or `Alt` to invoke the corresponding modifier action.
- **`Backspace`**: Deletes filter characters while filtering; when not filtering, navigates back to the parent menu.
- **`Escape`**: Dismisses the menu.

## Configuration & Styling

Default properties on `NeedContext` can be customized. Properties that affect generated CSS should be changed **before** calling `NeedContext.init()`:

```javascript
// CSS / layout defaults (set before NeedContext.init())
NeedContext.gap = "0.5rem"
NeedContext.side_padding = "0.5rem"
NeedContext.compact_padding = "0.3rem"
NeedContext.item_sep = "4px"

// Runtime defaults
NeedContext.min_width = "25px"
NeedContext.min_height = "25px"
NeedContext.center_top = 20
NeedContext.back_icon = "⬅️"
NeedContext.back_text = "Back"
NeedContext.clear_text = "Clear"
NeedContext.autohide_delay = 500
NeedContext.autohide_threshold = 5
NeedContext.autoclick_delay = 500
NeedContext.autoclick_lock_amount = 2
```

### CSS Selectors

You can override the default light theme with your own stylesheet using these selectors:

- `#needcontext-main` — Full-viewport fixed overlay.
- `#needcontext-container` — Menu box (`#needcontext-container.needcontext-compact` in compact mode).
- `#needcontext-title`, `.needcontext-title-icon`, `.needcontext-title-number` — Title bar and its parts.
- `.needcontext-item`, `.needcontext-normal`, `.needcontext-separator` — Menu rows and dividers.
- `.needcontext-item-selected` — Currently highlighted/selected row.
- `.needcontext-button`, `#needcontext-back`, `#needcontext-clear` — Back and clear-filter buttons.
- `.needcontext-icon`, `.needcontext-image`, `.needcontext-text` — Row content elements.
- `.needcontext-highlight`, `.needcontext-bold`, `.needcontext-picked` — State/style modifiers.

## Demo & Tests

- Open `index.html` in a browser to try out element-anchored, coordinate-positioned, and nested submenu examples.
- Open `tests.html` in a browser to run the automated test suite.

## License

MIT License — see [LICENSE](LICENSE) for details.
