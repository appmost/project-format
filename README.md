# Appmost Project Format

Appmost Project Format is the open specification for `.appmostapp` project
packages. The current reference release is **2.20.0**, with **documentVersion 2**.
The semantic reference release, decoder major and numbered stored project
versions are separate axes.

Reference 2.20.0 adds a fixed scenario clock and relative timestamps. Local HTTP responses can vary by request parameters or call order and include an optional delay.

Reference 2.19.0 adds video playback and PDF sharing to shared App Clip prototypes. Offline Android Debug apps can use scenario HTTP responses and initial variable values.

Reference 2.18.0 adds optional local HTTP responses and initial variable values for Appmost test scenarios. HTTP responses can include JSON objects, lists, scalars and errors.

Reference 2.17.0 adds optional signed horizontal bars with a formatted zero label and per-point value labels in SwiftUI and Jetpack Compose.

Reference 2.15.0 adds web support for refreshing RevenueCat purchase state, scrolling to a paginated list item, list action sheets, and legacy inset button rows.

Reference 2.14.0 adds `longPressActions` to rows and their children. Native iOS, iPadOS and Android renderers run the actions when a row is pressed and held. The versioned specification records platform availability. Earlier reference artifacts remain immutable.

Reference 2.2.0 added the optional general row field `maxCellWidth` for centered,
responsive content. Existing types keep their introduction versions. The
canonical public Git 2.0 files and the published 2.1.0 and 2.1.1 artifacts
remain byte for byte unchanged.
See [the publication errata](publication-errata.json) for the exact five
historical introduction errors and the separately retained mislabeled website
2.0 evidence.

Appmost is the reference implementation. Appmost Design opens and previews the
format with a smaller authoring surface. Product source code, customer data
and private migration fixtures are not part of this repository. Renderer
availability and a complete product release remain separate from reference
publication.

## Specification and releases

- [Normative 2.20.0 specification](spec/2.20.0.md)
- [Release manifest and artifact checksums](releases.json)
- [Current type registry](registry/2.20.json)
- [Current app, page, version and test data schemas](schemas/2.20/)
- [Chart properties and preset defaults](registry/chart-properties-2.20.json)
- [Frozen 2.19.0 specification](spec/2.19.0.md), [registry](registry/2.19.json)
  and [schemas](schemas/2.19/)
- [Frozen 2.18.0 specification](spec/2.18.0.md), [registry](registry/2.18.json)
  and [schemas](schemas/2.18/)
- [Frozen 2.15.0 specification](spec/2.15.0.md), [registry](registry/2.15.json)
  and [schemas](schemas/2.15/)
- [Frozen 2.14.0 specification](spec/2.14.0.md), [registry](registry/2.14.json)
  and [schemas](schemas/2.14/)
- [Frozen 2.13.0 specification](spec/2.13.0.md), [registry](registry/2.13.json)
  and [schemas](schemas/2.13/)
- [Frozen 2.12.0 specification](spec/2.12.0.md), [registry](registry/2.12.json)
  and [schemas](schemas/2.12/)
- [Frozen 2.1.1 specification](spec/2.1.1.md), [registry](registry/2.1.1.json)
  and [schemas](schemas/2.1.1/)
- [Original 2.0 specification](spec/2.0.md), [registry](registry/2.0.json)
  and [schemas](schemas/2.0/)
- [Frozen website 2.1.0 registry](registry/2.1.json) and [schemas](schemas/2.1/)
- [Observed mislabeled website 2.0 artifacts](publication-history/observed-web-2.0/)

Versioned published artifacts are immutable, including reference candidates.
Compatible additions need a new minor release; editorial corrections need a
new patch and URL; breaking semantics need a new major and decoder version.

## Package layout

```text
MyProject.appmostapp/
├── app.json
├── versions/
│   └── 1/
│       ├── version.json
│       ├── localizations.json
│       ├── test-data.json
│       └── pages/
│           └── home.json
└── resources/
```

`app.json` selects the active version and lists every stored version. Each
numbered directory contains settings and pages. Localizations and test data
are optional. The validator checks the structure of each `test-data.json`
against the selected release schema without running scenarios.
Shared resources live at the package root. A format release such as 2.2.0 is
not a valid `versions/` directory name.

## Validate a project

Node.js 20 or newer is required. The validator has no package dependencies.

```sh
npm run validate -- examples/minimal.appmostapp
npm run validate -- examples/responsive-row-width.appmostapp
npm run validate -- examples/row-catalog.appmostapp --format-version=2.0.0
npm run check:releases
npm test
```

The default uses the release manifest's current reference. An unknown requested
release fails; it does not select a substitute. `documentVersion` remains 2
for every published 2.x reference.

The validator checks package and page indexes, document versions, page and
adaptive-pane references, row/action/value types, namespaced extensions,
published structural schema assertions, background overlays and pane actions.
It checks artifact hashes and exact historical introduction errata in the
release suite. It does not execute expressions, authenticate services or
establish that a renderer supports every valid feature.

The schema evaluator intentionally supports the closed assertion set used by
these reference schemas. Unsupported schema keywords or external references
fail explicitly. It is not a general-purpose JSON Schema implementation.

## New in 2.2.0

`maxCellWidth` caps the complete styled row, including content padding and
outer margins, and centers it in the available width. Rows shrink to fit
narrower containers. The value is a positive integer in logical points
(Apple pt, Android dp, web CSS px); omission or `null` leaves the row uncapped.
The field also applies to nested rows in `childProperties.children`.

The [responsive row-width example](examples/responsive-row-width.appmostapp/)
shows a capped ordinary row. Validation establishes the contract;
it does not certify a renderer's visual behavior.

## Existing 2.1 capabilities

- Adaptive pages compose two existing normal pages with compact stack behavior
  and expanded content regions. Open page can replace a semantic pane.
- Background contrast overlays preserve content and page-graph semantics.
- Donut charts use ordered data points and an optional selected segment index.
- Navigation and toolbar items support dynamic icon expressions.
- Web appearance selects standard, glass, brand or material navigation styling.
- Speech transcription and remote row values retain explicit per-renderer
  support and runtime requirements.

These features were already represented in the 2.1.0 reference. The 2.1.1 patch
corrects documentation and five introduction literals; it does not backdate
arbitrary additions or normalize old project content.

## Implementation support

A valid project may require features unavailable in a particular renderer.
The [current registry](registry/2.20.json) declares support per type.

| Format surface | iOS (SwiftUI) | Android (Compose) | Appmost Design |
| --- | ---: | ---: | ---: |
| Row types | 94/94 | 94/94 | 94/94 in the SwiftUI preview |
| Action types | 74/76 | 54/76 | 17/76 in the editor and interactive preview |
| Value types | 20/20 | 20/20 | 19/20 readable; 16/20 directly selectable |

Row preview support does not mean every property has an editor control.
Appmost Design exposes `copyString`, `delay`, `dismiss`,
`dismissTabBar`, `doNothing`, `multipleActions`,
`openAnotherPage`, `openWebPage`, `playSound`, `popPage`,
`resetNavigation`, `scrollPage`, `shareLink`,
`showActionSheet`, `showDialog`, `showInfoPopup` and
`transcribeSpeech`. The registry remains authoritative for platform scope.

`element`, `longInteger` and `unknown` are readable but not directly
selectable in Appmost Design. `remoteRows` is neither readable nor selectable
there. Unsupported and retired names remain documented; they do not authorize
silent replacement behavior.

## Examples and chart reference

[The minimal example](examples/minimal.appmostapp/) is a small valid package.
[The historical row catalog](examples/row-catalog.appmostapp/) covers the 93
canonical 2.0 row types; it is not a claim to contain all 94 current types.

The current chart types are `barChart`, `lineBarChart`, `areaChart`,
`rangeChart` and `donutChart`. The
[chart registry](registry/chart-properties-2.2.json) specifies their properties.
The [visual row catalog](https://www.appmost.ai/format/rows/) and
[chart reference](https://www.appmost.ai/format/charts/) are explanatory, not
pixel-normative.

## License

Licensed under the Apache License 2.0. Appmost names and logos remain protected
trademarks. Format support does not imply Appmost endorsement.
