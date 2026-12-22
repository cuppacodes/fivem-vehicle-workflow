# Dumping vanilla cars

Read when a fact is not in this skill, or when you need Rockstar parts.

`scripts/yft2xml` is a CodeWalker.Core console app that dumps named vanilla models to XML.

1. Install the .NET 8 SDK. For a local copy without an installer, download Microsoft's script from
   `https://dot.net/v1/dotnet-install.ps1` first, then run `./dotnet-install.ps1 -Channel 8.0 -InstallDir <dir>`.
2. `git clone https://github.com/dexyfex/CodeWalker scripts/yft2xml/CodeWalker` (or pass `-p:CodeWalkerDir=...`).
3. Set the environment variable `GTA5_DIR` to the legacy GTA V install, then `dotnet run --project scripts/yft2xml -- <outdir> speedo granger burrito3`.
   It also writes each model's `dashboardType` to `dash_types.txt`.
4. Read the XML: shaders are listed in order under `<Shaders>`; each geometry has `<ShaderIndex>`, a `<Layout>`
   naming the vertex fields, and `<Data>` rows. `python scripts/light_ids.py <outdir>` tallies the lamp light IDs
   per model; adapt it to tally any other vertex field.

`scripts/kitdump` does more: `meta <model>` (the carcols/vehicles/carvariations files that mention a model), `yft
<model>` (every vanilla copy), `file <path.yft>` (your own gen8 yft: check what actually shipped; gen9 yfts fail to
load), `rel|awc <path>` (your own or another pack's audio, to diff against a working one). Build it like yft2xml, with
`-p:CodeWalkerDir=<the same clone, full path>`, then `kitdump <outdir> <mode> <args>`. Only `meta` and `yft` need `GTA5_DIR`.

Copy `scripts/` somewhere outside any downloads folder before building, and keep the GTA dump out of repos (it is
Rockstar's data).

## Vanilla parts library (kitbashing)

Every vanilla vehicle split into per-bone parts, built locally by `github.com/cuppacodes/gta-vanilla-parts` (tools
only: no Rockstar data, and no catalog derived from it, may ever go in a public repo). Reuse its tools before dumping
a car by hand; its README has the build steps.

- Pipeline: `partsdump export` (CodeWalker.Core, all archives, newest copy wins) -> `build_car.py` (Blender + Sollumz,
  one object per bone, highest LOD, `<car>__<bone>`) -> `make_index.py` -> `find_part.py` / `grab.py`.
  Sollumz already splits a vanilla yft into one drawable-model object per bone; the wheel is ONE `wheel_lf.child`.
- A car's textures are not all in `<car>.ytd`: also `<car>+hi.ytd` (gap filler) and `vehicles_<car>_interior.ytd`
  (dash, interior), plus shared `vehshare*` / `vehicles_*`. `givemechecker` is Rockstar's placeholder, not a file.
- Sollumz XML import takes `directory=` plus `files=[{"name": "x.yft.xml"}]`; it finds textures beside the XML and
  merges `_hi`. `obj.sz_lods.set_highest_lod_active()` picks the VERYHIGH mesh.
- Image paths: write `//../raw/...` yourself (`os.path.relpath` to the .blend folder). `save_as_mainfile(relative_remap=True)`
  plus `make_paths_relative` produced `//..\..\..\..\` junk and every texture rendered magenta.
- Enhanced-only (gen9) cars (`arbitergt astron2 cyclone2 ignus2 s95`) are 2-tri stubs in the legacy install.
- Scale: 931 models = 19 GB raw, 5.7 GB .blend, about 20 min to build on 16 threads (8 Blender processes).
