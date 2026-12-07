# Reef Hunter VR

A spearfishing game for Meta Quest 2 and Quest 3 that runs in the browser (WebXR).
On a Quest 2 the game starts on Low graphics (fewer pixels, fewer fish, no shadows) so it stays smooth; change it in Settings → General → Graphics.

Spear invasive lionfish and reef fish, stuff them into your containment tube, get them sized by Sal at the Weigh Station, and sell them at the Bait & Gear shop for upgrades.

## The ocean
A big bounded area with seven zones: Home Reef, Kelp Forest, Coral Garden, The Drop-off, the Shipwreck, Seagrass Meadow and Rocky Pinnacles. Most reef fish live around rocks and hide behind them when you get close.

## Day and night
Settings → General → Time of day: Day, Sunrise or Night. The dock sky is a real 360° sky photo for each one. At night the dock lanterns glow and the water is dark, so your dive light (X) really matters.

## Sea life
Only the invasive Lionfish may be speared. Everything else is protected and your spear passes by them: Blue Tang, Snapper, Parrotfish, Grouper, Clownfish, Pufferfish, Flounder, Moray Eel, Mandarinfish (Coral Garden), Seahorses (Seagrass Meadow), Hammerhead sharks and a Manta ray.
In VR keep holding GRIP on both hands: let go and your spear or tube sinks to the sea floor, and you grip it there to pick it back up. Lost something or stuck? Pause menu → UNSTUCK puts your gear back in your hands and takes you to the dock.
Your tube holds 10 fish. Huge fish (90 cm and up, very rare) go in the catch bag on your back (reach over your shoulder), which holds 2. Press A to let a fish go.

## Spearguns
After a shot the spear stays out on its rope: pull it in (hold A, or grab the rope with your left hand and pull).
Then reload: grab the front of the gun with your left hand and pull the bands back (or hold A).

## Gear (Bait & Gear shop)
Pole spears: Fiberglass (free), Aluminum (150), Carbon (500), Pro Carbon (1200).
Spearguns: Reef Speargun (3000), Pneumatic Speargun (7500), Carbon Railgun (15000).

## Play on Quest 3
Open the GitHub Pages link in the **Quest Browser** and press **ENTER VR**.

## Play / test on a PC
Run `node serve.js` and open http://localhost:8080. Without a headset you get the desktop test mode with a draggable 2D controller rig.

## Controls (VR)
- Right trigger: hold to pull the pole spear back, let go to shoot / click menus
- Push a speared fish into the containment tube in your left hand
- B or click a thumbstick down (computer: Esc or M): menu, shown on your left hand in VR. Settings has two tabs: General and View & Spear. In a dive it pauses: resume, settings, view & spear (field of view, height, spear hand, spear length, glove colour), or surface (asks "are you sure?" first). Swimming up to the surface asks too.
- Left-handed mode (View & Spear → Spear hand: Left): the spear goes in your left hand and the tube in your right; all buttons swap with them
- Left stick: walk / swim
- Right stick: turn, up / down
- Left trigger: lionfish sonar
- X: dive light
- Left grip: let go of the containment tube / grab it again (any way you hold it, it stays that way)
- Y: call the tube back to your hand

## Credits
Arms model: `models/arms_low_poly.fbx` (low poly rigged arms).
Underwater ambience: `sounds/underwater-ambience.mp3` (freesound_community, "underwater ambience").
Dock deck wood: `models/dock/` "Stained Pine" texture from Poly Haven (CC0), shrunk to 1024 px.
Sea floor and beach sand, rock surface: `models/ground/`, `models/dock/beach_sand_*` from Poly Haven "Coast Sand 01", "Coast Sand 02" and "Seaside Rock" (CC0), shrunk to 1024 px.
Skies: `models/sky/` from the Poly Haven HDRIs "Radkow Lake" (day), "Lakeside Sunrise" and "Lakeside Night" (CC0), shrunk to 2048 px JPEGs and turned so the sun is over the sea.
Lanterns and Sal's fisherman's hat: `models/dock/lantern.glb`, `models/dock/fishermans_hat.glb` from Poly Haven (CC0), converted and made lighter in Blender.
Fish models: `models/fish/` from the 3D Fish Pack by polyy.ai (CC0), made lighter for the Quest with `tools/shrink-fish.html`.
