# Neon 808 · Crowd Lab

[Play Neon 808 on GitHub Pages](https://switch-900.github.io/cyborgs/)

A mobile WebGL 2 test world featuring MrE’s 808 Bitcoin Cyborgs. The player and all walking cyborgs have empty hands. The game runs entirely in your browser.

Choose a cyborg by number, trait or inscription ID. Drag the 3D preview to rotate it and select a Nexus motion to try it. Enter Neon 808 to play. Tap the portrait to switch cyborgs, return to the picker or export the current VRM.

## Connect a wallet

Open the picker in a supported Bitcoin wallet browser or a browser with a wallet extension. Choose Connect wallet, then select the provider. Neon 808 matches inscription IDs reported by the wallet against the original 808 MrE cyborgs. Select the shortened address to refresh or disconnect. You can always play as a guest. The filter is for convenience and does not authenticate ownership. No signing, payment or transaction is required.

The integration uses [Nexus Stack](https://github.com/switch-900/nexus-stack/tree/65472fb) wallet wrappers, a bundled Nexus OnchainWalletConnect adapter with the balance lookup removed, and RapierOC 0.14.0 for swept player collisions against city geometry. The page bundles the physics code locally. The recursive build uses the original Nexus Rapier inscription parts. Walking cyborgs make room for the player without affecting the crowd benchmark simulation.

## Test your phone

1. Tap Crowd / FPS, then Start crowd test. Keep the same orientation and leave the game visible for about 65 seconds.
2. Check the 32, 48 and 64 walker rows. Counts exclude the player. Visible is the average number of walkers in the camera frustum.
3. Use Save CSV to keep your results. Repeat with Lite graphics for a lower-resolution run without reflections.

The test marks a stage green when average FPS reaches 30, retains at least 80% of solo FPS and the 95th percentile frame time stays within 50 ms. A phone can reach 30 FPS and still miss the other two targets. Results stay on the device.

On touch screens use the stick, Sprint and Jump. Space or Jump triggers a normal jump. A jump landing at least 1.5 m below takeoff adds one forward roll. Try sprint-jumping off the second cyan cargo case. Drag to orbit and tap the portrait to switch characters. Keyboard controls include WASD, Shift, Space, C for the roster and B for crowd settings.

## Hosting

The game entry point is docs/index.html. Serve the entire docs directory over HTTPS or localhost, including content/ and loader.js. GitHub Pages serves the root of the gh-pages branch. To publish an update, copy the contents of docs on main to the root of gh-pages and push that branch. The engine bundle includes third-party library notices. Nexus animation IDs are listed in nexus-animations.txt. Artwork and character designs are attributed to MrE.
