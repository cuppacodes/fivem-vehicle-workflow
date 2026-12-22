# Custom engine sound (granular)

Read when a vehicle gets its own engine sound, or its engine or turbo is silent. Read from vanilla with CodeWalker.

**Chain:** vehicles.meta `audioNameHash` → dat151 `CarAudioSettings` of that name, which links to two things.

- `.Engine` → `VehicleEngineAudioSettings`. This holds the turbo whine, ignition and gear whine. The Hauler's diesel
  turbo whine is `hash_11CD1928`.
  - **Turbo upgrade (mod 18) swaps in the `Upgraded*` fields.** Left as `null_sound` / 0, fitting the turbo silences
    it. Vanilla (254 engines tallied): `TurboWhine` null on nearly all, `UpgradedTurboVolumeBoost` 700,
    `DumpValveProb` 100, `UpgradedDumpValve` `hash_C0108E98` (most) or `hash_6E002307` (the tuner flutter: futo,
    blista2, sultan, issi2, elegy2). `UpgradedTurboWhine`: `hash_F4BC47C5` sedans and compacts, `hash_E159A100`
    classics and muscle, `hash_D7E28E12` muscle and sports. Buses, emergency vehicles, trucks and the Rumpo/van
    templates leave them all null, so check this when you copy a van's settings.
- `.GranularEngine` → `GranularEngineAudioSettings`, whose `EngineAccel` points to a dat54 `GranularSound`.
  - That sound has six channels: engine/exhaust × accel/decel/idle.
  - Each channel is `ContainerName` = `dlc_x/name` (the `.awc`) plus a stream name.
  - `GranularClock` = [accel min, max], [idle, idle], in Hz.
  - `ExhaustAccel` is just an EnvironmentSound with ChannelID 1, e.g. `hash_C5E111FE`.

**Streams:** in the `.awc` they are 48 kHz mono PCM, roughly 8 s per accel or decel sweep and about 1 s of idle.

**Grains:** one grain is one engine cycle (720° of crank), so for any 4-stroke the grain frequency is rpm/120.
Each grain row holds:

- the sample offset;
- the cycle Hz, smoothed: rising on accel, falling on decel, flat on idle;
- the peak |int16| in the grain;
- a 21-grain centred moving average of that peak.

**Loops:** lists of consecutive grain indices at steady RPM. There are 5–7 per accel or decel stream and none in
idle.

**ContainerPaths (silent engine if missing):** the dat54 must list every `.awc` its sounds stream from, right after
`<Version>`: `<ContainerPaths><Item>DLC_X\name</Item></ContainerPaths>` (uppercase DLC folder, backslash). Working
packs have it; without it the game loads the rel but the engine was silent (found in a build; not in public docs).

**FiveM:**

- Add `files {}` entries for the `.rel` and `.awc` files.
- `data_file 'AUDIO_GAMEDATA' 'audioconfig/x_game.dat'`
- `data_file 'AUDIO_SOUNDDATA' 'audioconfig/x_sounds.dat'`
- `data_file 'AUDIO_WAVEPACK' 'sfx/dlc_x'`
- The server log line "references data file 'audioconfig/x_sounds.dat' ... that does not exist" is normal for every
  audio pack (the client maps `.dat` to the `.dat54.rel` / `.dat151.rel` files): not the cause of silence.

**Templates:** the vanilla Rumpo items (van_1_eur_4cyl) and the Valentines B-Type (a DLC car with its own granular
engine).

**Tools:** CodeWalker.Core `XmlAwc.AwcYft` / `XmlRel.GetRel` build these from XML. Rels round-trip byte-identical;
awc files are the same content but not the same bytes.

**Making one from a recording:** track RPM through the recording (pitch of the firing frequency), cut grains at one
engine cycle each (refine the cut points by correlation with the neighbouring grain), splice accel/decel sweeps from
pieces at matching RPM, write the grain table and loops, build the rel/awc with CodeWalker.Core, and render an
offline preview (replay the grains along a fake RPM curve) to listen to before any game test. Use a recording you
have the rights to (CC0 or your own).
