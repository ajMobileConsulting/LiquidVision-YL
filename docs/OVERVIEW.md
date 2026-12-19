# LiquidVision-YL - Overview

Repo owner: ajMobileConsulting (Lou, Digital Done 4 You). Last updated 2026-12-05 by Claude.

## Status

Reference. Last commit 2025-11-18 ("added/changed code please test rebase").

Lou (2026-12-04) asked to keep old and practice repos, not archive them: "some projects we can finish and polish together for iOS review when needed". If this one is picked up, the same iOS standards as the active apps apply (tests, zero warnings, HIG, App Review rules).

## What it is

LiquidVision: a SwiftUI app that labels a photo with Core ML (MobileNetV2) and scores the sentiment of the label with Apple's Natural Language framework. Code written by Yassine Lamtalaa.

| Question | Answer |
|---|---|
| Who it's for | Reference for Lou. Lou reviewed the project and wrote `Feedback.md` ("Core ML Phase 1 Feedback", 2025-10-21, score 80%). |
| Why it exists | Productivity / learning: a reviewed example of Core ML + MVVM-C used for teaching and comparison. |
| Tech | Swift 5.10, SwiftUI, PhotosUI, Core ML, Vision, NaturalLanguage, XCTest (from the README). |
| Services / data | None. Models run on the device. |
| Where it runs live | Nowhere. |

## File map

| Path | What |
|---|---|
| `LiquidVision/` | App code (MVVM-C: services, view models, views, coordinators) |
| `LiquidVisionTests/, LiquidVisionUITests/` | Tests |
| `Feedback.md` | Lou's review with a score table |
| `Test_*.PNG, Test_Coverage.PNG` | Screenshots used in the review |

## More

- [ROADMAP.md](ROADMAP.md) - what is next (no active work)
