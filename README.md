# Ciakoo App Suite

**Web App Suite and modular UI/Canvas/HTML5 APIs in pure JavaScript — zero dependencies and zero telemetry. Licensed under AGPL-3.0-only.**

**Ciakoo App Suite** is an extensible ecosystem of standalone web applications and reusable UI, 2D Canvas, and HTML5 libraries developed entirely in **pure JavaScript**, with **zero third-party code**, **zero external dependencies**, and **zero telemetry**.

Designed for digital sovereignty, minimal energy footprint, and long-term maintainability, the architecture runs natively in any standard web browser—including legacy or low-power hardware—without build pipelines, bundlers, or external runtime packages. It also integrates a built-in **1-Click Assistive Mode (`AUTO`)** to facilitate pointer tracking and drawing via sequential clicks for users with reduced mobility or assistive pointing devices.

---

## 1. v1.0 Core Release Modules

The initial **v1.0 Core Release** delivers **15 independent modules** (**8 complete web applications** and **7 shared API libraries**), establishing the foundation for future applications and functional extensions.

### Applications (8 Core Modules)

| Application | Description | Shared APIs Used | Raw / Deflate Size |
| :--- | :--- | :--- | :--- |
| **AddressBook** | Contact management & indexed address book | `colorPalette` *(optional)* | 46.4 KB / 14.4 KB |
| **AudioRecorder** | Low-latency client-side audio capture, DSP & analysis | *None (standalone)* | 89.7 KB / 24.6 KB |
| **Calculator** | Standard, scientific & programmer calculator with interactive Bitboard | *None (standalone)* | 55.9 KB / 18.0 KB |
| **Calendar** | Multi-scale schedule, events & reminders with UTC normalization | *None (standalone)* | 48.0 KB / 16.0 KB |
| **Camera** | Photo/video capture with real-time filters & composition guides | *None (standalone)* | 66.5 KB / 21.5 KB |
| **DocLive** | Multi-tab rich-text/HTML editor with isolated live preview & offline export | `WYSIWYG`, `ASSEMBLER`, `Tabs`, `colorPalette` | 89.2 KB / 29.0 KB |
| **Painter** | Multi-canvas raster/vector 2D graphics editor with 1-Click `AUTO` mode | `colorPicker`, `MagicWand`, `SelectionMask` | 213.6 KB / 69.0 KB |
| **Stickers** | Sticky notes & sandboxed executable HTML/JS Smart Notes | `WYSIWYG`, `ASSEMBLER`, `Tabs`, `colorPalette` | 41.8 KB / 14.0 KB |

### Shared Libraries (7 Core API Modules)

| API Identifier | Short Name | Description | Raw / Deflate Size |
| :--- | :--- | :--- | :--- |
| `API.HTML.ASSEMBLER.GGC.M1` | **ASSEMBLER** | Document packaging, binary media detection & self-extracting offline HTML export | 47.6 KB / 15.5 KB |
| `API.UI.colorPalette.GGC.M1` | **colorPalette** | Procedural color matrix selector, native picker & continuous Alpha channel | 11.4 KB / 3.8 KB |
| `API.UI.colorPicker.GGC.M1` | **colorPicker** | Continuous HSL/RGB/HEX color picker & Alpha channel rendered on `<canvas>` | 14.3 KB / 4.6 KB |
| `API.Canvas.MagicWand.GGC.M1` | **MagicWand** | Non-recursive color-area segmentation, edge feathering & vector contour extraction | 6.7 KB / 2.2 KB |
| `API.Canvas.Tools.SelectionMask.GGC.M1` | **SelectionMask** | 2D selection mask composition, animated marching-ants border & pixel extraction | 8.0 KB / 2.6 KB |
| `API.UI.Tabs.GGC.M1` | **Tabs** | Multi-tab state controller & UI bar with dual-theme and headless modes | 6.7 KB / 2.2 KB |
| `API.EDITOR.WYSIWYG.GGC.M1` | **WYSIWYG** | Rich-text visual editor with HTML5 sanitization & configurable toolbar | 43.6 KB / 14.1 KB |

---

## 2. Execution & Integration Modes

* **Dual Execution Mode (Sandbox & Standalone):** Every application is engineered to run either inside an isolated W3C/HTML5 `<iframe>` sandbox or directly embedded into any web page in **Standalone / Drop-In** mode without proprietary host lock-in.
* **Hybrid Persistence:** Modules support local client-side storage (`IndexedDB`, `localStorage`, `sessionStorage`, `File API`) out of the box, as well as optional remote persistence delegated to an external Host via decoupled IPC hooks.
* **Reusable Modular APIs:** All shared libraries expose explicit public interfaces (DOM container mounting or factory functions, configurable options/callbacks, and graceful degradation) so third-party developers can adopt individual modules independently.
* **Optional Reference Mini-Injector:** A lightweight, non-binding Vanilla JS Mini-Injector is provided as a reference utility for security validation—demonstrating deterministic frame lifecycle management, dynamic resizing, anti-memory-leak cleanup, and strict `postMessage` / `MessageChannel` validation.

---

## 3. Core Technical Standards

* **Lexical Isolation & Scope Security:** Each module encapsulates its internal state within private closures with explicit context binding (`window` / `document`), preventing global namespace collisions and protecting internal state from external scripts.
* **Zero-Asset Procedural Rendering:** Direct DOM manipulation, procedural 2D `<canvas>` graphics and icons with zero external font or image requests, and deterministic asynchronous queues to prevent race conditions.
* **Safe Window Lifecycle:** When hosted inside an application frame, modules detect close notifications and warn users about unsaved changes before termination.

---

## 4. Roadmap & Extensibility

The suite is architected to grow organically over time with additional zero-dependency applications and shared UI/Canvas modules while maintaining backward compatibility across its core APIs:

* **v1.0 Core Release:** Extraction, decoupling, security auditing, documentation, and test suite for the initial 15 modules (8 Applications + 7 Shared APIs) and the reference Mini-Injector.
* **Future Releases (v1.x+):** Addition of new pure-JavaScript productivity and media utilities, extended Canvas/DSP primitives, and community-contributed modules adhering to the zero-dependency standard.

---

## 5. License

Released under the **GNU Affero General Public License v3.0 (`AGPL-3.0-only`)**. See the `LICENSE` file for full details.
