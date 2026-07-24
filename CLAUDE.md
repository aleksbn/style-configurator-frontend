# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project overview

Style Dial is the **frontend** (React + TypeScript + Vite) of a full-stack clothing configurator. Users pick a garment, customize part options and colors on a live SVG mock-up, see live pricing from the backend, manage a cart of configured items, and generate a PDF summary. It talks to a companion backend API (models/pricing/config/PDF) and to [The Color API](https://www.thecolorapi.com) for hex-to-name lookups.

## Commands

```bash
npm run dev       # Vite dev server with HMR (default port 5173, auto-bumps if in use)
npm run build     # tsc -b (project-references build) + vite build
npm run lint      # eslint .
npm run preview   # preview a production build locally
```

There is no test suite/framework configured in this repo (no test script, no test runner dependency).

### Type-checking gotcha

This project uses TypeScript **project references** (root `tsconfig.json` has `"files": []` and references `tsconfig.app.json` + `tsconfig.node.json`). Running `npx tsc --noEmit` from the root checks *nothing* silently. To actually type-check, use `npx tsc -b` (what `npm run build` does) or run `tsc -b --noEmit` if you want to skip emitting build info.

### Dependency version pin

`typescript` is pinned to `~6.0.3` (tilde, patch-only) deliberately. Bumping to TypeScript 7 breaks `npx eslint` immediately: `typescript-eslint@8.x` reaches into a TS-internal API (`shared.js` expects a `Cjs` property) that no longer exists in TS7's program-watch code, throwing `TypeError: Cannot read properties of undefined (reading 'Cjs')`. Don't upgrade `typescript` past 6.x until `typescript-eslint` ships explicit TS7 support.

### Environment

Needs `VITE_BACKEND_URL` (companion backend base URL) and `VITE_COLOR_API_URL` (`https://www.thecolorapi.com`) — see `.env.development`.

## Architecture

### Routing & page flow

`App.tsx` fetches all models on mount (`fetchModels` thunk) and blocks on a full-screen spinner until loaded, then renders `Navbar` + `AnimatedRoutes` inside a `BrowserRouter`. `AnimatedRoutes.tsx` wraps `<Routes>` in a single top-level `AnimatePresence`, with each route's element wrapped in its own `fade`-animated `motion.div` (keyed by `location.pathname`) so page transitions animate on navigation.

Flow: `/` (Landing) → `/products` (Selection: pick a model) → `/compose` (Configurator: customize colors/parts, price, add to cart) → `/final` (Cart review, price breakdown, PDF export).

### Redux store (`src/store/`)

`configureStore` wraps a `combineReducers` of `models`, `configuration`, `cart`, `webSite` in `redux-persist` (`persistConfig.whitelist = ["configuration", "cart"]` — only cart and the in-progress configuration key survive a reload; `models` is always refetched). Cart items are `{ configKey, size, quantity }`; `addToCart`/`updateCartItem` merge entries that share the same `configKey`+`size`, summing quantities.

### The config-key encoding (`src/helpers/configKey.ts`)

This is the central data format tying the configurator, cart, and pricing together. A config key looks like:

```
modelId:code-value[-typeCode]:code-value[-typeCode]:...
```

e.g. `TSH:collar-ff0000-collarA`. `modelId` matches a specific `IModel.id` (garment variant, globally unique across all model groups — e.g. `TSH`, `PLS`, `LBT`, `STP`, `JNS`, `LSH`, `SNK`), and each part segment encodes an option code, its chosen value, and optionally a multi-option type code. `buildConfigKey`/`parseConfigKey`/`stringifyConfigKey` convert between an `IModel`'s live selected state and this string; `redoReduxModel` (`src/helpers/modelHelper.ts`) does the reverse — given `allModels` and a config key, it `structuredClone`s the matching base model and re-applies the encoded part selections, returning a fully-configured `IModel` ready to render. This is how the Configurator's "edit from cart" flow and the Final page's cart item preview reconstruct a model from just its stored config key.

### Model data shape (`src/models/Model.ts`)

`IModelsData` (as returned by `GET /models`) is `Record<groupName, IModelGroup>`, where each `IModelGroup` has `options: Record<string, IModel>` — e.g. group `"upper"` contains `IModel`s keyed `"t-shirt"`/`"polo-shirt"`. Code that needs a flat list of every purchasable garment variant does `Object.values(data).map(g => g.options).map(Object.values).flat()` (see `Final.tsx`'s `allModels`, `Configurator.tsx`). Each `IModel.options` is itself `Record<string, IOption>` — a part (e.g. collar, sleeve) with a `value`/`default_value` color and, if it has `multi_option_type`, a set of named sub-variants (each with its own `part_ids` used to toggle SVG element visibility).

### SVG re-coloring (`src/helpers/modelHelper.ts` → `redoModel`)

Configured colors/visibility are applied to the rendered garment by direct DOM manipulation after the model's SVG is injected (`react-svg`'s `<ReactSVG>`): `redoModel` walks `selectedModel.options`, finds elements by class name (`document.getElementsByClassName(optionTypeName)`) and sets `fill`/`stroke` attributes directly, and for multi-option parts toggles `visibility` on elements found via `part_ids` (`document.getElementById`). This runs on a short `setTimeout` after the SVG mounts (it needs to already be in the DOM) — it is **not** React-driven state, so anything that changes an option's visual result has to go through this function, not just component re-render.

### Desktop/mobile component pairs

Several pages have entirely separate components for desktop vs. mobile layouts rather than one responsive component: `Options`/`MobileOptions`, `ConfigureOptions`/`MobileConfigureOptions`, `Cart`/`MobileCart`, `PriceBreakdown`/`MobilePriceBreakdownDisplay` (naming varies slightly per page). Breakpoint switching uses the `useBreakpoint()` hook (`src/hooks/useBreakpoints.ts`: `mobile` ≤768px, `tablet` ≤1024px, `desktop` above) or ad-hoc `window.innerWidth` checks — check which one a given page uses before assuming a single source of truth for "is this mobile".

### Animation system (`src/animations/`)

Framer Motion variant factories, not components:
- `Fade.ts` — `fade(delayIn, delayOut, durationIn, durationOut)` and `fadeAndIncrease` (fade + scale) for modals/dialogs.
- `Slide.ts` — `SlideUp`/`SlideRight`/`SlideLeft(delayIn, delayOut, durationIn, durationOut, withOpacity, distance)`.
- `FadeAndSlide.ts` — `fadeInSlideSideOut`: fades in in place, slides out to a side on exit.
- `animationHelper.ts` — shared `negate()` for distance values.
- `Motion.ts` — `animated(variants)` returns `{ variants, initial: "initial", animate: "animate", exit: "exit" }`, the standard prop bundle every animated element spreads (`{...animated(fade(...))}`) instead of repeating those four props by hand. Prefer this over inlining `variants`/`initial`/`animate`/`exit` — most of the codebase has been refactored to use it, and new animated elements should follow the same pattern unless they need non-standard variant labels (rare; a couple of spots intentionally omit `exit` for one-time entrance-only animations with no `AnimatePresence` unmount to animate).

**Known trap:** if a component that changes its exit-animation content also has *its own* CSS `transition` on the animated element (e.g. `transition: all …`), the CSS transition fights framer-motion's own transform/opacity writes and the element visibly moves/fades less than siblings without a competing transition. Scope any CSS `transition` on a `motion`-driven element to the specific properties it actually needs (never `all`), or drop it if unused.

**Known trap:** don't hand-roll a `setTimeout` with the same duration as an `AnimatePresence` exit animation to "swap in new content after the old content finishes exiting" — the JS timer and framer-motion's own exit-completion tracking race each other and the new content silently fails to mount on alternating runs. Let a single `AnimatePresence` (`mode="wait"` if only one thing should be visible at a time) drive the transition off a `key` change instead of manually nulling state and delaying the real update.

### Price/PDF

`src/helpers/price.ts` and `src/helpers/pdfHelper.ts` handle per-item and cart-total price shaping and PDF content assembly; PDF rendering itself uses `@react-pdf/renderer` (see `pages/Final/PdfGenerator` and related).
