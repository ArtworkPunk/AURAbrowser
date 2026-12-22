<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&height=220&color=0:08090B,50:15171B,100:25282D&text=AURA&fontColor=F4F4F5&fontSize=76&fontAlignY=42&desc=Quiet%20focus.%20Clear%20direction.&descAlignY=62&descSize=16&animation=fadeIn" width="100%" alt="AURA — Quiet focus. Clear direction." />

<br>

<img src="https://readme-typing-svg.demolab.com?font=Inter&weight=400&size=17&duration=3200&pause=1100&color=A7A9AE&center=true&vCenter=true&width=650&lines=A+calmer+space+for+the+web.;Less+noise.+More+intention.;Your+browser.+Your+pace." alt="A calmer space for the web. Less noise. More intention. Your browser. Your pace." />

<br><br>

![Windows](https://img.shields.io/badge/WINDOWS-17191D?style=for-the-badge&logo=windows&logoColor=white)
![Go](https://img.shields.io/badge/GO_1.24%2B-17191D?style=for-the-badge&logo=go&logoColor=00ADD8)
![Wails](https://img.shields.io/badge/WAILS_V2-17191D?style=for-the-badge)
![WebView2](https://img.shields.io/badge/EDGE_WEBVIEW2-17191D?style=for-the-badge&logo=microsoftedge&logoColor=white)

<br><br>

**AURA Browser** is a lightweight, monochrome browser for Windows — built to keep the web close and distractions far away.

[Features](#features) · [Preview](#preview) · [Build](#build-from-source) · [Architecture](#architecture) · [Roadmap](#roadmap)

</div>

---

## The idea

AURA is built around one principle:

> **The browser should stay out of your way.**

Designed as an ultra-lightweight Windows application, AURA combines a restrained monochrome interface with the system Microsoft Edge WebView2 engine. The goal is a fast, focused browsing experience in a compact native application.

No visual clutter. No unnecessary layers. Just the tools you need, arranged with intention.

## Preview

<div align="center">

<img width="1274" height="812" width="94%" alt="image" src="https://github.com/user-attachments/assets/b3d3f054-0619-4948-a822-04698f4e364d" />


<sub>AURA · New tab · Dark monochrome interface</sub>

</div>

## Features

| Feature | Description |
|---|---|
| **Custom tab system** | Tab switching, closing, context menus, and link handling. |
| **Focused start page** | Clock, date, search, quick-access tiles, and folders. |
| **Bookmarks** | Responsive bookmarks bar with favicon shortcuts. |
| **Search suggestions** | Search hints and URL/title synchronization. |
| **Ad blocking** | AdGuard filter cache with approximately 50,000 domains and DOM filtering. |
| **Anti-tracking** | Domain-based blocking and page-element filtering. |
| **Password manager** | Save prompts, password storage, autofill, and CSV import/export. |
| **Downloads** | Native save dialog and a dedicated download history page. |
| **Picture-in-picture** | Built-in PiP control. |
| **Appearance** | Custom wallpaper, blur, dimming layers, and visual settings. |
| **Privacy controls** | Clear cookies and website data. |
| **System controls** | Zoom and DNS settings. |
| **Native file dialogs** | Windows file selection and save dialogs. |

## Architecture

AURA uses a native Go application shell while Microsoft Edge WebView2 handles website rendering.

```text
┌─────────────────────────────────────────────┐
│                 AURA Browser                │
├─────────────────────────────────────────────┤
│                                             │
│            Wails v2 application             │
│                  Go 1.24+                   │
│                                             │
├─────────────────────────────────────────────┤
│              Frontend interface             │
│               HTML / CSS / JS               │
├─────────────────────────────────────────────┤
│            Microsoft Edge WebView2          │
│              Website rendering              │
├─────────────────────────────────────────────┤
│                 Windows OS                  │
└─────────────────────────────────────────────┘
```

### Technology

| Layer | Technology |
|---|---|
| Backend | Go 1.24+ |
| Desktop framework | Wails v2 |
| Website engine | Microsoft Edge WebView2 |
| Frontend | HTML, CSS, JavaScript |
| Native integration | Windows APIs / Win32 |
| Window | Frameless Wails window |

The WebView2 control is hosted as a native child window using Win32 `SetParent` and `WS_CHILD`. UI-sensitive WebView operations are handled on a dedicated STA thread (`runUIThread`).

## Privacy

AURA includes browser-side privacy features designed to reduce unwanted advertising and tracking:

- **AdGuard filter data** — a local `aura_adblock.txt` cache containing approximately 50,000 domains.
- **DOM filtering** — page-element filtering alongside domain-based blocking.
- **Site-data controls** — clear cookies and website data.
- **Password tools** — save and autofill credentials, with management through the passwords page.

Privacy features do not guarantee complete anonymity or protection against every form of tracking. Their effectiveness depends on configuration, filter data, and the websites being visited.

### Requirements
- Windows
- Go 1.24 or newer
- Wails CLI v2
- Microsoft Edge WebView2 Runtime
- Wails platform build dependencies

AURA targets a compact executable of approximately **12–15 MB**. Actual size may vary by build configuration and included assets. WebView2 is provided by the system and is not bundled as a complete browser engine inside that target size.

## Project structure

```text
aura-browser/
├── main.go
├── app.go
├── frontend/
│   ├── index.html
│   ├── style.css
│   └── app.js
├── build/
│   └── bin/
└── README.md
```

### Core files

| File | Responsibility |
|---|---|
| `main.go` | Wails window setup, DOM-ready hook, and Chromium host rules. |
| `app.go` | Browser core, tabs, WebView2 integration, native dialogs, downloads, privacy, and system controls. |
| `frontend/index.html` | Tab bar, navigation, bookmarks, prompts, settings, and internal pages. |
| `frontend/style.css` | Monochrome design system, layout, wallpaper layers, blur, and visual states. |
| `frontend/app.js` | Tabs, search suggestions, shortcuts, folders, wallpaper, history, downloads, and password UI. |

### Internal pages

| Internal URL | Purpose |
|---|---|
| `aura://default` | Default start page |
| `aura://appearance` | Appearance settings |
| `aura://privacy` | Privacy controls |
| `aura://passwords` | Saved passwords |
| `aura://extensions` | Extensions page |
| `aura://history` | Browsing history |
| `aura://downloads` | Download history |


<div align="center">

<img src="https://capsule-render.vercel.app/api?type=rect&height=2&color=0:35383D,100:111214&section=footer" width="100%" alt="" />

<br>

### AURA

*Browse with intention.*

<sub>Less noise. More focus. A better way to experience the web.</sub>

<br><br>

<a href="#top">Back to top ↑</a>

</div>
