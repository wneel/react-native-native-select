# Changelog

All notable changes to this project are documented here.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the project follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html). Dates are npm publish dates. Where the git history does not record what shipped in a release, the entry says so instead of filling the gap.

## [3.0.4] - 2026-12-19

Documentation only, no code change.

### Changed

- **The README previews show 3.0.** The three GIFs were recorded on 1.x, before the `Select` wrapped the app's own field. They are re-recorded on 3.0.3 (the menu growing out of your own field on iOS, the inline wheel, the native list on Android), cropped to the control and served from `screenshots/` in the repo: 2.8 MB in all, down from 18.6 MB.

## [3.0.3] - 2026-11-05

Android only.

### Fixed

- **A `Select` tapped while the keyboard is up now opens at full height.** The list is measured once, against the room around the field at the moment it opens. With the keyboard up that room stops at the keyboard, and in a sheet that rides the keyboard the field then slides back down as the keyboard closes: the list followed the field but kept its height of a few rows, until a scroll made it measure again. On Gboard the list also took the keyboard's focus, which turned the number pad into a letter keyboard under it. The `Select` now closes the keyboard first and opens the list once the field has held still for three frames (600 ms at most), so the list is measured where it will be used. With the keyboard down nothing changes: the list opens on the tap.

## [3.0.2] - 2026-10-30

Android only.

### Fixed

- **A `Select` inside a `Pressable` (or any JS touchable) now opens on a real finger.** A finger held still still sends a stream of small moves. Once a JS responder is granted, React Native makes that responder's view intercept every move (`JSResponderHandler.onInterceptTouchEvent`, checked on 0.87.1), even when it asked not to block the native responder, so the `Select` received a cancel and the list never opened. A synthetic tap (`adb shell input tap`, most test runners) sends no move, which is why tests passed while phones failed. The `Select` now keeps its ancestors from intercepting while the touch is still a tap, and lets go once the finger travels past the touch slop, so a drag that starts on the field still scrolls the view around it.

## [3.0.1] - 2026-10-14

iOS only.

### Fixed

- **The iOS component is now rendered by Fabric itself.** The package never declared `codegenConfig.ios.componentProvider`, which current React Native needs to register a third-party iOS component (checked on 0.87.1), so iOS drew every `Select` through the legacy-view interop layer. The overlay pattern hid that; 3.0's children did not: the interop layer mounted them beside the menu button instead of inside it, so the button's own title showed next to the app's field and the field took the tap.
- The async prop update no longer reads the props through a reference that a later update can replace.

### Removed

- `ios/RTNSelectManager.mm` and the legacy setters in `RTNSelect.mm`, the old-architecture path. Without them a missing Fabric registration fails loudly instead of degrading silently.

## [3.0.0] - 2026-10-14

Wrap your own field in the `Select`: its children are what the user sees, and a tap on them opens the native list.

### Changed

- **Breaking, Android.** The view is no longer an `AppCompatSpinner`. It is a container (`ReactViewGroup`) around its children that opens a `ListPopupWindow`, the window the spinner itself opened in dropdown mode, anchored under the field. Without children it draws nothing, so a bare `Select` that relied on the spinner showing the selected row now needs a field inside it.
- **iOS.** Children are drawn inside the menu button, so the button is what the user touches and what the menu grows out of. With children, the menu is used whatever `mode` says; without children nothing changes.
- **Android emits for every pick, including the row that was already selected,** the way iOS always has. A `selectedIndex` written from JS never emits, since the list is the only source of picks now.

### Why

An invisible overlay competes with its siblings for the touch. Android hands a touch to the sibling with the highest elevation first, whatever the order in JS, so an elevated field beside the overlay could leave the list closed. A parent sees the touch before any of its children, so a wrapped field cannot lose it. Wrapping also removes the `opacity: 0.02` constant and the background trick that hid the spinner's arrow.

### Added

- `pointerEvents="none"` turns the Android `Select` off without unmounting it. React Native applies that prop only in its own `View` manager, so this one applies it itself.
- The Android list sizes itself like the spinner's did: as wide as its widest row, never narrower than the field and never wider than the screen, with the current row checked and scrolled into view.
- The open list is dismissed when the `Select` unmounts or its `options` change.

### Removed

- The Android spinner's `setBackground(null)` (1.2.0) and its prop-ordering, echo and stale-row workarounds (2.0.2). None of them applies to a view that no longer is a spinner.

### Unchanged

- The props and the event. A `Select` without children is still a tappable box on both platforms, so 2.x overlays keep working while you move them.

## [2.0.2] - 2026-09-10

Android only. Nothing on the iOS side changed, and the JS API is untouched.

### Fixed

- **Writing `selectedIndex` no longer echoes an `onValueChange` back to JS.** The two ways a selection can change were indistinguishable, because the spinner's popup reports the row a person picked by calling the view's own `setSelection`, the same method the prop arrives through. `setSelection` therefore emitted unconditionally, and `onItemSelected` emitted again on top, so one tap produced two events and a prop write produced one for a value JS had just set. The view now tracks whether the list was opened by the user and emits once, for a real pick only.
- **No more spurious `onValueChange(0)` at mount.** Attaching an adapter makes an `AbsSpinner` select row 0 on its own, and that fired as a user change. iOS never reported it, so a component with no `selectedIndex` saw its handler run unprompted on Android only.
- **A negative `selectedIndex` no longer crashes the host app.** Callers spell "nothing selected yet" as the `-1` an `indexOf` returns, and a spinner has no empty selection. The bounds check was `getCount() > position`, which passes for `-1`, so it reached `ArrayAdapter.getItem(-1)` and threw `IndexOutOfBoundsException`. Out-of-range indices are now ignored the way iOS ignores them.
- **`selectedIndex` is no longer lost when it arrives before `options`.** Fabric applies props in whatever order RawProps yields, and a selection written against a null adapter used to be dropped, leaving the widget on row 0 and reporting `value: "unknown"`. The requested index is held and replayed once the adapter exists.
- **The widget stops rendering a stale row.** React Native swallows the `requestLayout()` that `AbsSpinner.setAdapter` depends on, so the spinner never re-measured its selected row and kept drawing the previous one. It now re-runs measure and layout on its own frame, the same workaround `ReactPicker` and `ReactSwitch` carry.
- **An unchanged `options` array no longer rebuilds the adapter.** Fabric re-applies every prop when any one of them changes, and callers routinely build the array inline, so most renders reset the adapter (and with it the spinner's selection) for an identical list.

### Changed

- **Events go through the `EventDispatcher` instead of `RCTEventEmitter`.** The legacy call only still worked under bridgeless through the `useFabricInterop` shim, which logged a soft exception on every event and dispatched with a surface id of `-1`. React Native's own message says it "will stop working with interop disabled".
- **The Android popup mode is pinned to `MODE_DROPDOWN`.** An `AppCompatSpinner` takes its mode from the host app theme's `spinnerStyle` at construction. AppCompat's own sets `dropdown`, but a vendor theme can hand back `dialog`, where the popup is an `AlertDialog` built on the React context. Pinning it makes the widget behave the same whatever theme it is dropped into. `mode` remains an iOS-only prop.

### Packaging

- `!android/.gradle` added to `files`. The 2.0.0 tarball shipped a stale gradle lock directory.

### Notes

- 2.0.1 was packed locally and never published; its `-1` guard is folded in here.

## [2.0.0] - 2026-09-03

### Changed

- **Breaking.** The codegen spec now imports everything from the public `react-native` root entry point instead of deep paths: `codegenNativeComponent` (was `react-native/Libraries/Utilities/codegenNativeComponent`), `ViewProps` (was `react-native/Libraries/Components/View/ViewPropTypes`), and the codegen types, now reached through the `CodegenTypes` namespace (were `react-native/Libraries/Types/CodegenTypes`). React Native's Strict TypeScript API, opt-in since 0.80 and the default from 0.87, maps every deep path to `null` in its `exports` map, so a consumer using it could not resolve the spec's imports at all: the spec fell back to `any`, and with it every `onValueChange` handler in their own code became an implicit `any`. The generated native artifacts are unchanged, verified by diffing the codegen schema before and after.
- **Breaking.** `peerDependencies.react-native` raised from `>=0.71.0` to `>=0.80.0`. The root re-exports the spec now relies on land in 0.80.0 and are absent from both the type definitions and the runtime `index.js` of 0.79.0 and earlier, where `codegenNativeComponent` would resolve to `undefined` at module load. Anyone below 0.80 stays on 1.2.1.

### Notes

- No API, prop or behaviour change, and no change to either platform's native code.

## [1.2.1] - 2026-08-27

### Documentation

- Rewrote the README: what the component actually renders on each platform, a comparison table against the four most-used picker libraries, an explicit Limitations section, an Accessibility section, and the invisible-overlay pattern (including the iOS `opacity: 0.02` hit-testing detail) written up with a complete field component.
- Added this changelog and `CONTRIBUTING.md`.
- Fixed two README bugs: the license badge's alt text named a different project, and the downloads badge said "per week" while the shield renders `npm/dm`, downloads per month.

## [1.2.0] - 2026-05-15

### Changed

- Android: `SelectView.init()` now calls `setBackground(null)`. The `AppCompatSpinner` no longer draws a background of its own, so the invisible-overlay pattern (your own styled view with a `Select` stretched over it) renders cleanly instead of showing platform spinner chrome underneath.

### Documentation

- Corrected the npm links in the README, which pointed at `npmjs.com/package/wneel/react-native-native-select` rather than `npmjs.com/package/react-native-native-select`.

### Notes

- Published to npm without a matching git tag. `v1.0.0`, `v1.1.0` and `v1.1.1` are tagged; 1.2.0 is not, and its release commit is `af2cdc8`.

## [1.1.1] - 2026-03-29

### Fixed

- Android build failure: `SelectViewManager` was missing `setTextColor`. `textColor` is an iOS-only prop, but codegen still generates it into `RTNSelectManagerInterface` from the TypeScript spec, and a manager that does not implement the generated interface does not compile. The method is a deliberate empty stub, and is documented as such.

### Added

- `LICENSE` file (MIT, Wayan NEEL).
- README badges: license, npm version, npm downloads.

## [1.1.0] - 2026-03-29

### Added

- `textColor` prop (iOS only), typed as `ColorValue`. It sets the `UIPickerView` text color through KVC and the dropdown button's title color through `setTitleColor:`. Unset, it resolves to `UIColor.labelColor`, so existing behaviour is unchanged and light/dark mode keeps working on its own. This closes [issue #1](https://github.com/wneel/react-native-native-select/issues/1), "Allow to specify textColor", where the wheel followed the system color scheme in a way that could not suit every app's palette.

### Changed

- `package.json` metadata: `repository` moved to the object form with an explicit `git+https` URL, and `publishConfig` was added (public access, npm registry).
- Dependency audit fixes in the lockfile. Development toolchain only: the package has no runtime dependencies.

## [1.0.2] - 2025-11-22

### Notes

- Published the same day as 1.0.0, with no commit of its own. See the note under 1.0.1.

## [1.0.1] - 2025-11-22

### Notes

- Published the same day as 1.0.0. The repository holds no commits between the `v1.0.0` tag and the next commit four months later, and the committed `package.json` version stayed at `1.0.0` until the 1.1.0 bump, so what changed in 1.0.1 and 1.0.2 cannot be reconstructed from history. Treat both as republishes of the 1.0.0 tree.

## [1.0.0] - 2025-11-22

### Added

- First public release: a Select component for React Native's New Architecture only, exposed as a Fabric native component through the `RTNSelectSpec` codegen spec. No JS rendering logic in the package.
- iOS (`ios/RTNSelect.mm`): one `RCTViewComponentView` holding both a `UIPickerView` and a `UIButton` with `showsMenuAsPrimaryAction` (iOS 14+), with `mode` deciding which one is hidden. Dropdown mode builds a real `UIMenu` out of `UIAction`s and marks the selected row with `UIMenuElementStateOn`. Selection funnels through one method that updates state, refreshes the menu and emits through the Fabric event emitter.
- Android (`android/src/main/java/com/rtnselect/`): `SelectView` extends `AppCompatSpinner` with an `ArrayAdapter` over the platform `simple_spinner_item` layouts, `SelectViewManager` implements the codegen-generated `RTNSelectManagerInterface` and maps the native `topValueChange` event to the JS `onValueChange` prop, and `SelectViewPackage` makes the whole thing autolink.
- Props: `options` (required `string[]`), `selectedIndex`, `mode` (`'dialog' | 'dropdown'`, default `dialog`, iOS only), `onValueChange` returning `{ value, index }`, plus all standard `ViewProps`.
- Ships raw TypeScript: `main`, `react-native`, `types` and `source` all point at `src/index.ts`, so there is no build step and no `dist/`. No runtime dependencies; peers are `react` and `react-native >= 0.71.0`.
- Demo screens for both platforms in `tests/ios_demo.tsx` and `tests/android_demo.tsx`.
- README with the three preview GIFs (dropdown, wheel, Android).

[Unreleased]: https://github.com/wneel/react-native-native-select/compare/v3.0.2...HEAD
[3.0.3]: https://github.com/wneel/react-native-native-select/compare/v3.0.2...v3.0.3
[3.0.2]: https://github.com/wneel/react-native-native-select/compare/v3.0.1...v3.0.2
[3.0.1]: https://github.com/wneel/react-native-native-select/compare/v3.0.0...v3.0.1
[3.0.0]: https://github.com/wneel/react-native-native-select/compare/v2.0.2...v3.0.0
[2.0.2]: https://github.com/wneel/react-native-native-select/compare/v2.0.0...v2.0.2
[2.0.0]: https://github.com/wneel/react-native-native-select/compare/v1.2.1...v2.0.0
[1.2.1]: https://github.com/wneel/react-native-native-select/releases/tag/v1.2.1
[1.2.0]: https://github.com/wneel/react-native-native-select/commit/af2cdc8
[1.1.1]: https://github.com/wneel/react-native-native-select/releases/tag/v1.1.1
[1.1.0]: https://github.com/wneel/react-native-native-select/releases/tag/v1.1.0
[1.0.2]: https://www.npmjs.com/package/react-native-native-select/v/1.0.2
[1.0.1]: https://www.npmjs.com/package/react-native-native-select/v/1.0.1
[1.0.0]: https://github.com/wneel/react-native-native-select/releases/tag/v1.0.0
