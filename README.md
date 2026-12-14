# Sandworm Subterranean Systems

## Sandworm Island Infrastructure

[**Open the visual command centre**](https://sandworm-subterranean-systems.auraofintelligence.workers.dev/command-centre)

The Gumpi ferry terminal upgrade is the starting point. The proposal keeps the Stradbroke Flyer at One Mile, rebuilds Junner Street for SeaLink and connects both landings to solar parking on Mallon Street. Try the two-way Dunwich loop before exploring the wider island network.

| Explore | What you can try |
| --- | --- |
| [Gumpi ferry proposal](https://sandworm-subterranean-systems.auraofintelligence.workers.dev/gumpi) | Walk through the terminal case, compare parking options and inspect the [3D stations](https://sandworm-subterranean-systems.auraofintelligence.workers.dev/gumpi-stations?site=junner). |
| [Dunwich loop trial](https://sandworm-subterranean-systems.auraofintelligence.workers.dev/tunnel-studio?start=straddie&service=stages) | Compare both directions to the ferries, follow excavation and allocate the sand. The simulation stops at the completed loop. Wider construction assumes the trial succeeds. |
| [Straddie map](https://sandworm-subterranean-systems.auraofintelligence.workers.dev/tunnel-studio?start=straddie) | Edit the V11 network of nine lines, compare junctions, explore beach access and check water constraints. |
| [SMBI household services](https://sandworm-subterranean-systems.auraofintelligence.workers.dev/smbi-builder) | Lay utility mains and property branches. Explore [maintenance access in 3D](https://sandworm-subterranean-systems.auraofintelligence.workers.dev/smbi-services?view=ride). The [passenger subway](https://sandworm-subterranean-systems.auraofintelligence.workers.dev/smbi-subway) is a separate model. |
| [Mallon workshop](https://sandworm-subterranean-systems.auraofintelligence.workers.dev/command-centre#workshop) | Visit the assembly shed, compare test beds and simulate TBM production for Dunwich and SMBI in parallel. |

The starting maps are included. Edits stay in the browser on the site where they were made. Export JSON to move a draft between devices or sites. Route lengths, cutting days and material quantities are educational scenarios. The proposed tunnels have no assumed funding or approval.

[Cloudflare edition source and tests](https://github.com/auraofintelligence/sandworm-subterranean-systems/tree/cloudflare-first-principles) · [Original GitHub Pages edition](https://auraofintelligence.github.io/sandworm-subterranean-systems/)

<!-- github-organisation:start -->

## Project links and history

- First substantive build: 14 June 2026.
- GitHub repository: [sandworm-subterranean-systems](https://github.com/auraofintelligence/sandworm-subterranean-systems).
- Public site (Cloudflare Workers): [Open Sandworm Subterranean Systems](https://sandworm-subterranean-systems.auraofintelligence.workers.dev/).
- Tunnel Studio: [Open Tunnel Studio](https://sandworm-subterranean-systems.auraofintelligence.workers.dev/tunnel-studio).

## Related public projects

Each link below reflects an evidenced family, lineage or direct connection. This project has 10 relevant public connections.

### Aura Systems Image Atlas source projects

- [aura-systems-image-atlas](https://github.com/auraofintelligence/aura-systems-image-atlas) - [public page](https://auraofintelligence.github.io/aura-systems-image-atlas/) - source project represented in this visual atlas.
- [civilisation-of-sand](https://github.com/auraofintelligence/civilisation-of-sand) - [public page](https://auraofintelligence.github.io/civilisation-of-sand/) - explicit cross-reference, shared community programme.
- [shared-table-initiative](https://github.com/auraofintelligence/shared-table-initiative) - [public page](https://auraofintelligence.github.io/shared-table-initiative/) - shared community programme.
- [straddie-clean-energy-superpower](https://github.com/auraofintelligence/straddie-clean-energy-superpower) - [public page](https://auraofintelligence.github.io/straddie-clean-energy-superpower/) - explicit cross-reference, shared community programme.
- [straddie-makerspace-lab](https://github.com/auraofintelligence/straddie-makerspace-lab) - [public page](https://auraofintelligence.github.io/straddie-makerspace-lab/) - shared community programme.

### Circular making and local infrastructure

- [grain-by-grain](https://github.com/auraofintelligence/grain-by-grain) - [public page](https://auraofintelligence.github.io/grain-by-grain/) - explicit cross-reference, shared community programme.
- [straddie-tip-loop-lab](https://github.com/auraofintelligence/straddie-tip-loop-lab) - [public page](https://auraofintelligence.github.io/straddie-tip-loop-lab/) - shared community programme.

### Direct and other supported connections

- [minjerribah-living-twin](https://github.com/auraofintelligence/minjerribah-living-twin) - [public page](https://auraofintelligence.github.io/minjerribah-living-twin/) - explicit cross-reference.
- [Minjerribah-Resilience](https://github.com/auraofintelligence/Minjerribah-Resilience) - [public page](https://auraofintelligence.github.io/Minjerribah-Resilience/) - explicit cross-reference.
- [minjerribah-screen-media-network](https://github.com/auraofintelligence/minjerribah-screen-media-network) - [public page](https://auraofintelligence.github.io/minjerribah-screen-media-network/) - explicit cross-reference.

<!-- github-organisation:end -->

Sandworm Subterranean Systems is an exploratory, self-sovereign public website about why careful subterranean work might matter: autonomous transport arteries, fewer wildlife road hits, less road damage, 24/7 town connection, erosion control, future tunnel spoil as a resource, geopolymer blocks, artificial reefs, quiet wave-energy questions, sand batteries, community wealth and film/documentary trails.

The current public site is hosted on Cloudflare Workers. This repository also contains the original static HTML site, which runs on GitHub Pages without a build service.

## Open Sandworm

- [Sandworm Subterranean Systems on Cloudflare Workers](https://sandworm-subterranean-systems.auraofintelligence.workers.dev/)
- [Tunnel Studio](https://sandworm-subterranean-systems.auraofintelligence.workers.dev/tunnel-studio)
- [Original GitHub Pages site](https://auraofintelligence.github.io/sandworm-subterranean-systems/)

## How it works

The source of truth is `tools/build_site.py`.

In simple terms:

1. The Python file stores the page list, builder list, and source links.
2. Running it writes the public `.html` pages.
3. The builder pages let a visitor fill in a small form, preview Markdown, copy it, or download a `.md` file.
4. Draft WebP hero images live in `assets/img/heroes/` and can be replaced later without changing the page structure.

## Local build

```powershell
python tools\build_site.py
```

Then open `index.html` in a browser, or run a tiny local server:

```powershell
python -m http.server 8080
```

## Public posture

This is a proposal and exploration workbench. It does not claim approval from Traditional Owners, Elders, councils, governments, schools, businesses, sponsors, scientists, engineers, or community groups.

The source documents are treated as raw concept material. Public claims should stay source-aware, consent-aware, and open to correction.

## Related pages

- [Minjerribah Screen & Media Network](https://auraofintelligence.github.io/minjerribah-screen-media-network/)
- [Minjerribah Living Twin](https://auraofintelligence.github.io/minjerribah-living-twin/)
- [Civilisation of Sand](https://auraofintelligence.github.io/civilisation-of-sand/)

## Licence and reuse

See `LICENCE.md` for the local Sandworm licence. In short: people control their own generated Markdown, the public repo can be studied or forked as a scaffold for public-interest repos with honest attribution, and Sandworm story materials, brand assets and claims cannot be repackaged or presented as endorsement.
