# Changelog

## 1.2.0

The premium GUI redesign. Built from commit `400cc46`, build ID `1.2.0+400cc464.20261204-132758`.

### New and changed
- **Redesigned menu**: floating sidebar with icons and counts, large header with search, tile-style module cards, a new settings panel, rebuilt controls (sliders with value bubble, switches, segmented controls, dropdowns, text inputs, key caps, tooltips, scrollbars, confirmation dialogs, notifications).
- **Inter font**: bundled and used by default in every theme (SIL Open Font License). "Minecraft" and "Unicode" fonts can still be chosen.
- **20 themes**: 7 new (Eclipse Glass, Frosted White, Midnight Purple, Aurora, Ocean Glass, Minimal, OLED Black) and Obsidian, Crimson and Monochrome retuned. Themes differ in card style, sidebar style, corner radius, border and gradient, not only colour. New theme settings: card style, sidebar style and menu scale. Old themes and settings still load.
- **Blur**: the menu uses the game's own background blur, limited by the menu quality setting.
- **Colour picker**: saturation/value area, hue, optional alpha, hex input, palette, and recent and saved colours that persist.
- **Wardrobe and 3D previews**: the mouse wheel now scrolls the settings panel instead of being captured by the preview. Zoom in, zoom out and reset-view buttons were added; dragging still turns the model. Cosmetic models are unchanged.
- **Sky Studio**: search, All/Night/Day/Favourites filters, large preset cards with a selected tick, favourite stars, a "My skies" list (select, favourite, duplicate, delete with confirmation), and a renderer status panel. Sky rendering is unchanged.
- **HUD Studio**: toolbar, widget list, properties panel, saved layouts, corner-handle resizing, layer ordering (`[` and `]` keys; Ctrl for front/back), selection outlines, guides. Snapping, undo/redo and screen-boundary protection are kept.

### Checks done before release
- 92 automated tests passed; strict mixin audits passed; the menu stayed within its draw-call budget on every page (offline measurement).
- Offline preview renders of the main menu, module settings, colour picker, Wardrobe, Sky Studio, HUD editor stage, profile manager and theme selector.

### Known limitations and unverified in game
**The author has not run 1.2.0 in Minecraft.** Everything above is verified by automated tests and offline renders only. In particular, these are untested in game:
- **Inter font** rendering (baseline, clipping, missing glyphs).
- **Blur** appearance and performance.
- **Frame rate** of the menu (the 1.1.x low-FPS menu problem was not re-measured). Compare with 1.1.5 if you notice slowness.
- **HUD Studio** toolbar, panels, corner resizing and layer keys with a real mouse (offline previews show only the editing stage).
- **Wardrobe** preview buttons and wheel behaviour; **Sky Studio** favourites and My skies.
- **Frosted White** (the light theme) has had one render check; some wells and highlights may have weak contrast.
- Compatibility with Sodium and Iris was reviewed but not exercised in game.

Other limits: animation is eased transitions rather than a separate engine; Sky Studio is a panel inside the menu, not a full-screen page; in-game notifications still use the vanilla toast style.

Please report problems with your crash report (if any) and the steps that led to it.

## Earlier versions
1.0.0 to 1.1.5 were not published here.
