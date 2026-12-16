<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img alt="Omni Platform: Collect → Connect → Discover. OmniField, OmniShed, OmniGIS, Omni3Dx and OmniSyte." src="assets/banner-light.svg" width="100%">
</picture>

<p align="center">
  <img alt="Offline first" src="https://img.shields.io/badge/offline-first-0AA9C0?style=flat-square">
  <img alt="No telemetry" src="https://img.shields.io/badge/telemetry-none-33434F?style=flat-square">
  <img alt="No account, no licence server" src="https://img.shields.io/badge/account-not%20needed-33434F?style=flat-square">
  <img alt="Android and Windows" src="https://img.shields.io/badge/platforms-Android%20%C2%B7%20Windows-0AA9C0?style=flat-square">
  <img alt="English and Bahasa Indonesia" src="https://img.shields.io/badge/language-EN%20%C2%B7%20ID-33434F?style=flat-square">
</p>

**Omni** comes from the Latin *omnis*: all, every, the whole. The Omni Platform is five geoscience apps that carry data
from the outcrop to the decision: **collect** it once in the field, **connect** it in one checked database, then
**discover** what it means in maps, 3D models and statistics. Every app works offline, keeps your data on your own device,
and speaks the same data words (Hole_ID, From, To, Sample_ID, Easting, Northing, RL…).

## The apps

<table>
  <tr>
    <th></th><th align="left">App</th><th align="left">What it does</th><th align="left">Runs on</th><th align="left">Get it</th>
  </tr>
  <tr>
    <td><img src="assets/icons/omnifield.png" width="44" alt=""></td>
    <td><b><a href="https://github.com/Aroharyo/omnifield">OmniField</a></b><br><sub>COLLECT · v2.0.2</sub></td>
    <td>Field app: stations, structures, samples and photos on offline maps; drillhole logging with core-tray photos; COGO survey tools; AR structure measurement on oriented core; a pocket reference of field notes.</td>
    <td>Android 8+<br>phone &amp; tablet</td>
    <td><a href="https://github.com/Aroharyo/omnifield/releases/latest">Download</a><br><a href="https://github.com/Aroharyo/omnifield#user-guide">User guide</a><br><a href="https://github.com/Aroharyo/omnifield/blob/main/CHANGELOG.md">What's new</a></td>
  </tr>
  <tr>
    <td><img src="assets/icons/omnished.png" width="44" alt=""></td>
    <td><b><a href="https://github.com/Aroharyo/omnished">OmniShed</a></b><br><sub>CONNECT · v2.1</sub></td>
    <td>Geological database: drillholes, assays, QAQC and approvals in one checked store. 42 checks on every import, lab certificates read as they come, 8 user roles, tested with 1.2 million rows.</td>
    <td>Windows 10/11</td>
    <td><a href="https://github.com/Aroharyo/omnished/releases/latest">Download</a><br><a href="https://github.com/Aroharyo/omnished#user-guide">User guide</a><br><a href="https://github.com/Aroharyo/omnished/blob/main/CHANGELOG.md">What's new</a></td>
  </tr>
  <tr>
    <td><img src="assets/icons/omnigis.png" width="44" alt=""></td>
    <td><b><a href="https://github.com/Aroharyo/omnigis">OmniGIS</a></b><br><sub>DISCOVER · MAP · v1.6</sub></td>
    <td>2D maps: edit, analyse and print geology maps, sections and field sheets. 125 tools, 1,316 map symbols plus 205 geology patterns, 200+ coordinate systems including DGN95 and TM-3.</td>
    <td>Windows 10/11</td>
    <td><a href="https://github.com/Aroharyo/omnigis/releases/latest">Download</a><br><a href="https://github.com/Aroharyo/omnigis#user-guide">User guide</a><br><a href="https://github.com/Aroharyo/omnigis/blob/main/CHANGELOG.md">What's new</a></td>
  </tr>
  <tr>
    <td><img src="assets/icons/omni3dx.png" width="44" alt=""></td>
    <td><b><a href="https://github.com/Aroharyo/omni3dx">Omni3Dx</a></b><br><sub>DISCOVER · MODEL · v3.5</sub></td>
    <td>3D workspace: drillholes, sections, seam models, wireframes, volumes by bench and plans. 391 tools on 11 tabs, found with Ctrl+K; reads 30 file types and writes 17.</td>
    <td>Windows 10/11</td>
    <td><a href="https://github.com/Aroharyo/omni3dx/releases/latest">Download</a><br><a href="https://github.com/Aroharyo/omni3dx#user-guide">User guide</a><br><a href="https://github.com/Aroharyo/omni3dx/blob/main/CHANGELOG.md">What's new</a></td>
  </tr>
  <tr>
    <td><img src="assets/icons/omnisyte.png" width="44" alt=""></td>
    <td><b><a href="https://github.com/Aroharyo/omnisyte">OmniSyte</a></b><br><sub>DISCOVER · ANALYSE · v3.6.1</sub></td>
    <td>Analytics and reports: QAQC, statistics, 248 diagrams that each cite their source, 12 deposit models, explained machine learning, and a one-click report in Word.</td>
    <td>Windows 10/11</td>
    <td><a href="https://github.com/Aroharyo/omnisyte/releases/latest">Download</a><br><a href="https://github.com/Aroharyo/omnisyte#user-guide">User guide</a><br><a href="https://github.com/Aroharyo/omnisyte/blob/main/CHANGELOG.md">What's new</a></td>
  </tr>
</table>

<sub>Installers and user guides are published on each app's <b>Releases</b> page as they become available.</sub>

## One data loop

```mermaid
flowchart LR
  src1([Outcrops · trenches · drill rigs]) --> F
  src2([Lab certificates]) --> S
  src3([Old files: Excel · shapefiles · DXF · grids]) --> S
  subgraph COLLECT
    F[OmniField<br/>field app]
  end
  subgraph CONNECT
    S[(OmniShed<br/>checked database)]
  end
  subgraph DISCOVER
    G[OmniGIS<br/>2D maps]
    X[Omni3Dx<br/>3D models]
    Y[OmniSyte<br/>analytics and reports]
  end
  F -- "OmniShed package" --> S
  S --> G
  S --> X
  S --> Y
  G -. "KMZ / GeoPDF layouts back to the field" .-> F
  classDef app fill:#0AA9C0,stroke:#077F91,color:#ffffff;
  class F,S,G,X,Y app;
```

## Install

| | Android (OmniField) | Windows (OmniShed, OmniGIS, Omni3Dx, OmniSyte) |
|---|---|---|
| **Get** | the `.apk` from the app's latest release | the `…-Setup-x.y.z.exe` from the app's latest release |
| **Install** | open the file and allow "Install unknown apps" for your browser or file manager | per-user install, **no admin rights**; if SmartScreen warns, choose *More info › Run anyway* |
| **Check** | compare the `.sha256` file with the download | `Get-FileHash .\<file>.exe` in PowerShell, compare with the release notes |
| **Update** | install the new APK over the old one; projects stay | run the new setup over the old one; projects and settings stay |

## What every Omni app shares

- **Offline first.** No account, no licence server, no telemetry, no automatic updates. Online maps and look-ups are features you switch on.
- **Your data stays yours.** Projects are ordinary files on your own disk or phone; the desktop apps log every network request they make.
- **One dataset, many views.** Select on a chart and it lights up on the map and the log.
- **Every result becomes data.** Domains, classes and calculations go back into the table as columns.
- **Methods you can cite.** Each diagram and model names its source.
- **One look.** The same ribbon, panels, colours and words in every desktop app; the field app follows the same style for touch.

## Built with

Electron · Capacitor (Android) · three.js · MapLibre · Leaflet · sql.js (SQLite) · Plotly.js · proj4 · SheetJS — every
library pinned and bundled, so the apps run with no internet connection.

## Contact

Questions, bugs and ideas: open an issue on the app's repository, or write to **fajriasfaro@gmail.com**.

<sub>© 2026 Aroharyo · fajriasfaro@gmail.com. All rights reserved.</sub>
