---
slug: guided-ar-kitchen-renovation-measuring-walls-not-corners
title: "Guided AR Kitchen Renovation: Measuring Walls, Not Corners"
description: Learn a unified iOS/Android workflow for accurate kitchen scans—tap two points per wall, auto‑generate hidden corners, verify with laser, and export a detailed RoomModel.
author: Vijay Thirugnanam
coverImage: ""
type: ex
createdTime: 2026-10-04T03:34:41.437Z
updatedTime: 2026-10-04T03:34:41.437Z
chatId: 3310fd1c-16ff-4af6-9ad4-250e4bc9cb8b
redirects: []
---
# Kitchen Renovation App — Measurement User Journey

## Decisions so far
- **Platforms:** iOS and Android, each with a **native** measuring module (Swift + ARKit, Kotlin + ARCore).
- **Not used:** RoomPlan (iOS-only, needs LiDAR) and Unity (larger app, weaker UI, licence costs once over the threshold).
- **Approach:** guided point-to-point AR measurement. Bluetooth laser or tape verifies the dimensions that matter most, and every value can be edited by hand.
- **Output:** one shared `RoomModel` (walls as 2D segments with a height, plus openings and fixtures placed on walls), with a `source` (scanned / laser / manual) and a confidence value on every dimension.

## Key design choice: measure walls, not corners
Kitchen corners are hidden behind cabinets and appliances. The user taps **two points on each visible wall surface** (above the countertop). The app fits a line to each wall and **intersects neighbouring wall lines to compute the corners**, including hidden ones.

## The flow
0. **Before scanning:** check AR support, a short checklist (lights on, counters clear, about 3 minutes), camera permission.
1. **Find the floor (~10 s):** coaching animation; a grid appears; this sets the floor height and which way is down.
2. **Trace the walls:** two taps per wall, snapping to the wall plane; a magnifier for precise taps; a live length label; a mini floor plan fills in. Near-90° corners snap square with a haptic tap. "Close room" appears when the outline reaches the first wall again.
3. **Ceiling height:** tap where wall meets ceiling; two readings on different walls; flag a difference over ~1 cm.
4. **Openings and fixtures:** pick a wall, then add windows (edges, sill, top), doors (edges, top, swing), sink/plumbing, gas/electrical outlets, radiators/vents/soffits. Short fixed prompts, one at a time.
5. **Review:** 2D floor plan with every dimension labelled and badged (● scanned, ✓ laser, ✎ manual). Warnings for walls not parallel and angles not quite square. Tap any value to edit or re-measure. **"Verify critical runs"** asks for laser/tape checks on the 2–4 dimensions that set cabinet sizes.
6. **Save and export:** `RoomModel` JSON to the planning part of the app; PDF floor plan for contractors.

## Live feedback
| Situation | What the user sees |
|---|---|
| Tracking limited | A specific reason ("Too dark", "Slow down"); tapping disabled until it recovers |
| Too far from the wall | "Move closer — within 2 m" |
| Reticle not on a detected plane | Grey reticle; hit marked lower confidence |
| Tracking lost / app sent to background | Points kept; resume per wall via relocalisation |
| Taps too close together | "Spread your points further apart" |

## Keeping iOS and Android the same
- One shared design spec: screens, copy, colours, step order.
- Shared logic (wall fitting, corner intersection, squaring, warnings, `RoomModel`), ideally in Kotlin Multiplatform, tested with the same fixtures on both platforms.
- Only the AR session, hit-testing, camera view and haptics are platform-specific.

## Accuracy guidance (rough figures — benchmark in real kitchens)
- AR point-to-point: ~1–5 cm, worse at long range. Fine for planning.
- Cabinet ordering needs ~±3 mm, so verify the critical runs with a laser or tape.
- Tell users to check final dimensions on site before ordering.

## UX principles
1. Never show a number you don't trust without a warning on it.
2. One instruction at a time.
3. Undo everywhere; keep every tap saved.
4. Show progress (the mini plan filling in).
5. Measure quickly, verify the critical numbers.
