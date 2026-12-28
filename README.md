# Strategic Commander

Experimental native iPhone and iPad space strategy game (Strat Cmd), with original Swift implementation. Economy, combat, map generation and opponent logic are approximations, rather than recovered original game logic. Multiplayer is not implemented.

## 0.1.0 build 23

This icon-update release uses the recovered build-23 source snapshot and approved icon. The original build used the build-22 project with a build-number override. This rights-clean build preserves the gameplay source and generated planet portraits but omits unused historical raster fighter references; the in-game fighter uses the SwiftUI vector drawing. Historical original-art references and private delivery records are excluded. The installed signed package is retained separately and is not byte-identical to this unsigned release.

The unsigned IPA can be re-signed for device use and requires iOS 17 or later. Engine checks passed for build/sell refunds, legacy saves, free starters and production. Build completed, but device gameplay is not verified.

## Build

Open StrategicCommander.xcodeproj in Xcode; for a device install configure your own signing team. XcodeGen may regenerate the project using project.yml. Run scripts/run-engine-checks.sh for the engine checks.
