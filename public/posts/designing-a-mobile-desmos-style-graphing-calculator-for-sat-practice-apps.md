---
slug: designing-a-mobile-desmos-style-graphing-calculator-for-sat-practice-apps
title: Designing a Mobile Desmos‑Style Graphing Calculator for SAT Practice Apps
description: Explore a split‑pane, draggable bottom‑sheet UI that keeps questions visible while offering a full‑screen graphing calculator on portrait phones.
author: Vijay Thirugnanam
coverImage: ""
type: ex
createdTime: 2026-12-27T03:18:42.851Z
updatedTime: 2026-12-27T03:19:22.069Z
chatId: 2fb6f719-c041-436b-b44c-0809f4bfe618
redirects: []
---
Building a graphing calculator into a mobile SAT practice app—especially for portrait phone screens like the iPhone Pro—comes down to two problems: **screen layout** (how to use the calculator without losing sight of the question or answer choices) and **calculator architecture** (whether to license Desmos or build a scoped alternative).

---

## 1. The Core Mobile UX Constraints

On a desktop screen or iPad, Bluebook's floating Desmos window works fine. On an iPhone Pro (~393×852 pt), a floating modal fails immediately because it covers the question, forces constant open/close toggling, and resets a student's flow.

A good mobile design needs to satisfy three requirements at once:

1. **See the question while working in the calculator.**
2. **Have enough room to enter expressions and inspect a graph comfortably.**
3. **Read and select the answer after finishing—without closing the calculator or losing equations.**

---

## 2. Recommended Layout: Persistent Draggable Split-Pane

The cleanest pattern on mobile is a **persistent, draggable bottom sheet with no dimmed backdrop**, paired with a dynamically resized scrollable pane above it.

### Two Live Panes
- **Top pane (Question + Answer Choices):** A normal `ScrollView` whose height adjusts as the sheet moves. Because there is no blocking overlay, the user can read the question at the top, scroll straight down to the A/B/C/D choices (or free-response box), and tap or check their answer while the calculator remains open.
- **Bottom pane (Calculator Sheet):** Stays mounted for the lifetime of the question so equations, sliders, and graph zoom state are never lost.

### Three Snap Points
1. **Half (~55% height, default):** The question remains readable in the top ~45% while the calculator runs below.
2. **Tall (~82% height):** Useful for inspecting dense graphs or multiple expressions, while still keeping a slim strip of the question visible at the top as a handle back.
3. **Peek Bar (~64–76 pt docked at the bottom):** One swipe down (or tapping a minimize chevron) docks the calculator into a slim bar instead of closing it. The calculator stays mounted in memory, equations stay intact, and the entire question, all answer choices, and the answer explanation are fully visible.

### Two Small Touches That Make a Big Difference on Mobile
- **Pin the latest result in the sheet's handle bar:** Mirror the active expression's evaluated output (for example, `x = 4.5` or `y = 2x + 3`) right inside the drag bar. When the student scrolls the top pane to the answer choices—or minimizes the sheet to the Peek bar—their computed number stays pinned right next to A/B/C/D for instant comparison.
- **Auto-collapse the math keypad:** On a phone, a custom math keypad easily eats ~40% of the viewport. Collapse it automatically when the user taps the graph canvas or hits Done so the expression list and graph have real breathing room inside the 55% split.

### React Native Implementation Notes
- Use `@gorhom/bottom-sheet` (or an animated flex split with Reanimated) configured with:
  - `backdropComponent={null}` so the top `ScrollView` stays fully touchable.
  - `enablePanDownToClose={false}` so swiping down always lands on the Peek bar rather than unmounting the calculator.
- Keep the calculator `WebView` mounted across snap changes so state never resets.
- Put a slim drag handle bar (~36 pt) at the top of the sheet with a **Clear** button on the left (only clears on explicit tap), the drag pill and latest result in the center, and a **Minimize/Expand** chevron on the right.

---

## 3. Can You Build a Desmos Calculator From Scratch?

**Short answer:** Yes, if you scope it to what Digital SAT students actually use. Rebuilding *all* of Desmos 1:1 from scratch is a multi-month project, but covering the core SAT workflow is very achievable.

### The ~90% SAT Students Actually Use (Very Doable)
- Standard arithmetic plus a **fraction/decimal toggle**
- Plotting explicit equations (`y = ...`), inequalities, and interactive **sliders** (`a`, `b`, `c`)
- Clickable grey dots for **intersections, x/y-intercepts, and vertices/extrema** (the #1 SAT Desmos technique)
- Value **tables** and linear/quadratic **regressions** (the #2 SAT Desmos technique)

### The Parts That Get Hard Fast From Scratch
- **Mobile touch math input:** Editing nested fractions, exponents, roots, and absolute values smoothly with a thumb cursor is notoriously tricky to get right.
- **Implicit graphing:** Rendering equations like `x^2 + y^2 + 4x = 12` cleanly while panning and zooming at 60 fps without jagged artifacts.
- **Reliable numerical solving:** Finding intersections and roots across arbitrary curves accurately without lagging the UI thread.

### Licensing Note on Official Desmos
Desmos's embeddable API (`Desmos.GraphingCalculator`) offers a free development key for prototyping, but requires a **commercial API license** for production apps.

---

## 4. The Practical Middle Ground: Local WebView Bundle

Instead of paying for a commercial license or writing every piece from zero, bundle lightweight open-source web libraries locally inside a React Native `WebView`:

- **Math input & mobile keypad:** **MathLive** (gives you a Desmos-like math field and customizable touch keypad out of the box)
- **Parsing & evaluation:** **math.js**
- **Interactive graphing:** **HTML5 Canvas** (or **JSXGraph** / **function-plot**) for pan/zoom rendering, paired with small custom numerical routines for intersections, intercepts, extrema, and linear/quadratic regressions

### Why This Works Well for an SAT App
- Works completely **offline** with zero licensing fees.
- Covers **~90–95% of real SAT Desmos workflows** in a fraction of the build time.
- Lets you closely mirror the **Bluebook conventions** students care about most—especially clickable grey intersection dots, sliders, and `~` regression syntax—so practice time builds real muscle memory for test day.
