# HellForge Expansion 0.9.4 — Experimental Build

> [!WARNING]
> Developer playtesting is complete and the versioned 0.9.4 player ZIP has passed package verification. The GitHub prerelease asset is awaiting publication. This is not a stable release. The stable release remains [0.9.2](https://github.com/SpartanGamesDoesRandomThings/Hellforge-Expansion/releases/tag/v0.9.2).

## Interface overhaul

Compared with the public 0.9.3 experimental build, this candidate integrates 25 additional development commits.

### Visual design
- Replaced continuous outer menu frames with illuminated corner brackets; outer brackets are thicker and longer.
- Editor columns now use subdued outlines and bright theme-colored selection trim.
- Selected tabs, equipment entries and tuner labels use edge-only highlights instead of full-face selection fills.
- Selected button and tuner faces recess slightly, moving the label and accent trim with the face while retaining their original clickable area.
- Added subtle UI-only glow to accent edges and selected binary indicator rails, without applying scene post-processing.
- Yes/No and On/Off controls use translucent, recessed faces with theme-colored selection rails.
- Search boxes remain stationary and opaque black for readability.
- The global search bar is hidden on the Presets page only.

### Navigation and tuner layout
- Restored non-collapsible tuner section banners.
- Tuner section headers stay visible while scrolling and are pushed away by the following section.
- Item and stat navigation have sticky, collapsible group headers.
- Sticky tuner headers display contextual section notes and catalog-sharing warnings.
- Removed the [EXT] label when it only indicates external provenance; ownership evidence remains in stat details and Mod conflicts. Actual conflicts and unattributed-difference warnings remain intact.

### Live game background
- Temporarily removed live background blur.
- When opaque background is disabled, the live game view is automatically dimmed by 32% across the viewport.
- No separate blur/dim toggle, capture callback or loader update is required for this change.

### Additional editor and diagnostics work
- Improved movement evidence and configuration/readback reporting; acceptance and actual gameplay outcomes are distinguished.
- Integrated model-scale recovery and Developer Studio layout validation.
- The bundled build also includes grouped Helldiver controls, searchable collapsed sections, shared diagnostic logs and recovery exports, integrated weapon profiles and ammunition slots, and refreshed arcade visuals. These are included features, not necessarily all new since the previous public experimental build.

## Testing and installation

Compatibility: Windows x64 · HellForge SDK 17 · game build 25480438. For authorized local/offline sessions only.

The developer has confirmed that playtesting is complete. Automated host tests, Windows compilation, Windows I/O smoke test, asset validation, ZIP integrity and SHA-256 verification passed. Specific prior gameplay issues should not be assumed resolved without explicit confirmation. Submit reproducible issues only through maintainer-authorized channels, with personal information removed.

Once the player ZIP is attached to a prerelease, install it through HellForge's Mods > Add mods menu without extracting it. Back up presets and retain the stable 0.9.2 package for rollback.

**Verified player package:** `HellForge-Expansion-0.9.4-experimental-518e2cd2e6ab.zip` (7,036,101 bytes). Internal manifest version: 0.9.4.

**SHA-256:** `98b08cf8a0552355b2315270e0c29f3031d675f5817630d995737b28e4350c85`
