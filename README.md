# Cabinet of Liminal Earths

*A Media-Archaeological Inquiry into Unnameable Landscapes*
Panagiotis Kalantzis, 2026. Web art.

**Visit:** https://panagkalan.github.io/pantheon-cabinet-adaf-/
Desktop Chrome or Edge, full screen, sound on. Phones and integrated graphics load a lighter version
automatically (`?q=high` or `?q=low` to choose).

Cabinet of Liminal Earths is a cabinet of curiosities you walk through in the browser. Set at night inside a digital Pantheon, it holds twenty objects in six layers, from a burial pit in the middle of the rotunda to the deep niches across from the entrance.

The objects come from places that maps leave out or blur: a border rock from an artificial island, a jar of dust, a fragment of satellite skin, a satellite view of a Pacific island blacked out, a broken slide projector, a hand-built crystal radio, a GIS printout from 2004, a phonograph cylinder, a passport for the Post-Anthropocene, the field notebook of a cartographer who is no longer there. Some were collected, some reconstructed, some invented, and each entry says which.

Every layer is a rite. The visitor descends into the pit, walks in procession to the altar, circles the marble stelae of obsolete machines, bends into the half-hidden corners where synthetic ecologies grow. Light gathers only where the visitor is and the rest of the building sinks into the dark. Sound is generated live and changes from layer to layer; an object touched by the cursor answers with a single note.

The cabinet treats dead devices and erased landscapes as things that still hold something. It is "not a mausoleum for obsolete media, but a dynamic terrain in which each artifact acts as an epistemic probe." The work belongs to GeoLogo-Graphia, a practice-based research on cartography, erasure and dwelling in the Post-Anthropocene.

## Press
[`press/`](press/): six stills (4800 × 2700 px, 300 dpi) and the technical rider.

## Credits
All third-party 3D models, textures, images and libraries are credited in the work itself, under
**About → Image credits / 3D models / Software**. Some models are licensed for non-commercial use only
(CC BY-NC, CC BY-NC-SA), so the work is shown in non-commercial contexts. Models from 3D Warehouse are used
as parts of this combined work under the 3D Warehouse Terms of Use and are not offered for download as
separate models. Satellite images of Vostok Island contain modified Copernicus Sentinel data (2026).

Texts, the structure of the catalogue and the speculative objects are by the artist. All sound is
synthesised live in the browser.

## Running it offline
A static site with no build step; three.js, three-mesh-bvh and the Draco decoder are bundled in `vendor/`.
Serve the folder over HTTP (for example `python -m http.server`) and open `index.html`.
