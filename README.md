# ORION Field Atlas

A standalone, single-player spatial and temporal simulation inspired by the TGS:ATE ORION platform. Open **index.html** in a modern browser. The page contains the renderer, world, controls, and simulation. It runs directly over file:// with no installation, credentials, network or build step.

## Fly the atlas

Choose a destination in the navigator and press **Set course**. After arrival, use the site’s action. For the field trial, visit Elder’s Garden, learn a technique in The Ascent, survey the Chronicles ridge, meditate at its sanctuary, and approve the record at ORION’s Gate. The Playground offers a local expedition marker. UIAR toggles a screen overlay. The Singularity is the starting hub.

Drag to orbit, scroll to zoom, or use the zoom and Overview buttons. Select a site by clicking its island. Focus the map to fly with W/A/S/D and change altitude with Q/E. Space pauses or resumes. The navigation panel also works with touch and keyboard.

## The fourth coordinate

The model stores three spatial coordinates and a time-indexed world state. Time advances in quarter-second simulation steps. Action events also create checkpoints. The time slider inspects position, destination, collected evidence, skills and decisions together. Choose **Replay** to play recorded frames, or **Branch here** to continue from that point while keeping the original future. **Latest** selects the newest frame of the chosen branch. Camera motion is independent of simulation time.

Each branch keeps up to 2,401 frames (up to ten minutes with no intervening action checkpoints). Sessions allow up to twelve branches. Save session writes to browser-local storage on request. File URL storage behavior varies by browser and file location. Restore resumes at the saved cursor with time paused.

## Architecture and provenance

Perspective-projected 3D meshes are drawn with the browser's Canvas 2D API. Islands, star field, orbits, names of field skills, and the five-step scenario were created for this independent prototype. The mode is a local atlas with simulated platform interactions. A hosted MMO, other players, production accounts, real-world project publication, and AR hardware integration are outside this build.

Project context: [TGS:ATE ORION blueprint](https://www.tgsate.com/orion-global-project) and [archived design record](https://github.com/meta-introspector/The-ORION-Project/blob/5236a1bd629f153ba60cef5810fdd18aa02aa2bd/ORIONS-GATE/THE_ORION_CHRONICLES_CURRENT.md).

The distribution ZIP includes this source and a portable Git bundle. To work in a normal Git checkout, run:

    git clone orion-flatstack.bundle orion-work
    cd orion-work

Then open index.html. This distribution also opens directly from the extracted folder.


## 13–5 cosmic architecture

Open [architecture.html](architecture.html) for a source-attributed interactive index to the thirteen-layer atlas and five-position observer route in Beth Jones / TGS:ATE's working theory. The page distinguishes established astronomy anchors from interpretive mappings and speculative hypotheses. It is an explanatory view, not a physical simulation or a change to the Field Atlas's existing navigation, state, or save model. The cross-repository game integration record is [here](https://github.com/enuminous/Orion-Game/blob/integration/cosmic-13-5-architecture/docs/COSMIC_13_5_ARCHITECTURE.md).


## Neutron–Neuron Bridge

Open [neutron-neuron.html](neutron-neuron.html) for the interactive Structural Gatekeeper explainer, proposed role correspondences, scientific precision constraints, and falsification tests. It links to the typed specification in [ORION-Game](https://github.com/enuminous/Orion-Game/blob/integration/cosmic-13-5-architecture/docs/NEUTRON_NEURON_FORMALIZATION.md).
