# kang-components

Generic, domain-free React UI primitives. Built to be consumed by Xunzi (and
anything else) while it migrates off `ymy-components` — see the
[Xunzi straddle epic](https://github.com/LoganConnor44/xunzi/issues/294).

## Design constraints

- **No app domain knowledge.** No HSK, challenge, friend, route, or Redux
  concepts. Primitives only.
- **CSS-first.** Simple interaction primitives return plain CSS strings — no
  CSS-in-JS runtime dependency. Use JS animation only when it earns the cost.
- **Additive, non-breaking APIs** before each manual npm publication.

## Install

```bash
npm install kang-components
```

`react` is an optional peer dependency — only required if you use a hook
(e.g. `useAnimatedAction`). The press primitives are pure strings and need
nothing.

## Press primitives

CSS-first press feedback. Each helper returns a plain CSS string you interpolate
into your styling layer (styled-components shown):

```ts
import styled from 'styled-components';
import { pressPrimary, pressSubtle } from 'kang-components';

// Action buttons (scale 0.95)
const Button = styled.button`
	${pressPrimary()}
`;

// Large tappable surfaces (scale 0.97)
const Tile = styled.button`
	${pressSubtle()}
`;
```

When the element also transitions other properties, pass them via
`extraTransition` so they share the one `transition` declaration:

```ts
const Row = styled.button`
	${pressSubtle('background-color 0.15s ease-out')}
`;
```

For elements whose `transform` is driven elsewhere (e.g. a JS spring), use the
`*Scale` variants, which animate the CSS `scale` property instead:

```ts
import { pressPrimaryScale, pressSubtleScale } from 'kang-components';
```

Under the system's Reduce Motion setting (`prefers-reduced-motion: reduce`) the
helpers drop the scale; anything passed as `extraTransition` still applies. The
same setting stops the `ToggleSwitch` / `ListItem` switch slide and turns
`Ripple` into a still fade. Spring-driven primitives (`BottomSheet`,
`AnimatedHeight`, `CircleIconButton`, …) use your app's own `@react-spring/web`:
set `Globals.assign({ skipAnimation: true })` there to stop them too.

Exports: `pressPrimary`, `pressSubtle`, `pressPrimaryScale`, `pressSubtleScale`,
plus the constants `BOUNCE_CURVE`, `PRESS_SCALE_PRIMARY`, `PRESS_SCALE_SUBTLE`.

## `useAnimatedAction`

Delays an action callback so visual feedback (ripple, press animation) is
perceived before the UI transitions away. Defaults to 180ms; clears pending
timeouts on unmount.

```ts
import { useAnimatedAction } from 'kang-components';

const act = useAnimatedAction();
const onClick = () => act(() => navigate('/next'));
```

## Action-sheet primitives

CSS-first layout for a bottom-sheet "actions" panel — a vertical container, a
list, and tappable action rows with subtle press feedback. Colors stay with the
consumer: `actionSheetRow` takes the pressed-state background, so Kang carries no
theme knowledge.

```ts
import styled from 'styled-components';
import { actionSheetContainer, actionSheetList, actionSheetRow } from 'kang-components';

const Container = styled.div`${actionSheetContainer()}`;
const List = styled.div`${actionSheetList()}`;
const Row = styled.button`
	${({ theme }) => actionSheetRow(theme.colors.surfaceVariant)}
`;
```

Per-row content (leading icon, label, destructive tint, ripple) is the
consumer's to layer on top of the row.

## `BottomSheet`

A draggable bottom sheet: an overlay plus a panel that slides up, closed by the
overlay, Escape, or a swipe down on the handle. It is a labelled modal dialog by
default (`aria-modal`, Tab trapped inside). Pass `modal={false}` when the page
behind must stay usable: no overlay element is rendered, so the page stays
visible, scrollable and tappable and a tap behind does not close the sheet;
`aria-modal` and the Tab trap are dropped. It is still a `role="dialog"` named by
`title`, takes focus on open and returns it on close, and Escape (with focus in
the panel) and the handle's drag still close it.

```tsx
<BottomSheet isOpen={open} onClose={close} title="Check-in" modal={false}>
	…
</BottomSheet>
```

Pass `resizable` to make the handle a resize grip: dragging up grows the panel and
dragging down shrinks it, clamped to `[minHeight, maxHeight]` (`minHeight`
defaults to 120; `maxHeight` also replaces the panel's `85dvh` cap). Only a drag
down past `minHeight` can close the sheet, by the same `closeThreshold` (of
`minHeight`) and `velocityThreshold` rules; a shorter one springs back. The body
scrolls when the content is taller than the panel. Control the height with
`height` + `onHeightChange`, or omit `height` to let the sheet keep its own
(it starts at the content height and resets on close).

```tsx
const [h, setH] = useState(() => vh * 0.75);
<BottomSheet isOpen={open} onClose={close} resizable height={h} minHeight={vh * 0.3}
	maxHeight={vh * 0.92} onHeightChange={setH}>
	…
</BottomSheet>
```

Pass `presentation="popup"` to draw the same dialog as a centred pop-up, for
example on a tablet or laptop: at most `maxWidth` px wide (default 520) and
`85dvh` tall (or `maxHeight`, when passed and smaller), with a scrolling body and
a short rise and fade instead of the slide. It has no handle and no drag, so
`resizable`, `height`, `minHeight`, `onHeightChange`, `velocityThreshold` and
`closeThreshold` are ignored. Everything else, `modal={false}` included, works as
it does for the sheet. The presentation may change while it is open: it does not
close or replay its entrance, and its content and focus stay. Choosing it is up
to you:

```tsx
<BottomSheet isOpen={open} onClose={close} title="Settings"
	presentation={isWide ? 'popup' : 'sheet'} maxWidth={560}>
	…
</BottomSheet>
```

## Build

```bash
npm run build   # tsc → dist (ESM + .d.ts)
```
