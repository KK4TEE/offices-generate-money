# offices-generate-money
Useful Offices Mod for Workers and Resources: Soviet Republic.

Most important changes: Vehicles now also need services, depending on their class and resource capacity. The civilian demand for services has been decreased.

This mod aims to give office buildings some actual use. With this script each city hall generates some amount of services. Services work as a kind of consumer good, needed by your citizens. If you do not have enough of them, you have to import them, on the other hand, if you generate excess services, you can export them abroad and make money.

In order to activate this mod, click on the Scripts button on the left hand side of the screen and choose the version you prefer (trading in rubles, in dollars, or both of them). You can also turn the script off.

### Service categories

The bureaucracy system has five supply buckets and four demand categories:

| Category | Demand source | Default office supply |
|---|---|---|
| **Vehicle Operators** | Vehicle operating overhead | Airport Control Tower |
| **Building Staff** | Passenger-station attendants | Airport Control Tower |
| **Civic** | Population | Party HQ, Secret Police |
| **Permits** | Construction offices and active sites | Technical University, Police Station |
| **Reserve** | Buffer for all four categories | City Hall |

Reserve fills deficits in priority order: **Vehicle Operators -> Building Staff -> Civic -> Permits**. Surplus dedicated supply fills its own cache; unused Reserve buffers the categories in the same order, then exports to the market. All four shortfalls can be imported.

Passenger stations with capacity **>= 200** need `ceil(capacity / 250)` Building Staff. Capacity is read from the station's `RESOURCE_TRANSPORT_PASSANGER` storage, so modded stations work without a hardcoded table.

### Office role markers

A finished office building can be re-tasked so its admin services feed a chosen bucket:

- **Civic Office** - its supply counts toward civic needs.
- **Permits Office** - its supply counts toward construction permits.
- **Building Staff Office** - its supply counts toward station staffing.
- **Vehicle Operators Office** - its supply counts toward vehicle operations.

Select the building, open the Scripts menu, and launch the matching marker. "Clear all office role markers" removes them. Markers are stored in the building's custom tag, which the game saves in `buildings_game.bin`, so they survive saving, reloading, and stopping/restarting the mod. A marker is lost only if you quit without saving, load an older save, or demolish and rebuild the building.

The markers apply to finished City Halls, Secret Police, Party HQ, Technical Universities, Police Stations and Airport Control Towers. Other buildings generate no admin supply, so marking them has no effect.

Default routing (used when no marker is present): City Hall -> Reserve; Party HQ and Secret Police -> Civic; Technical University and Police Station -> Permits; Airport Control Tower -> Vehicle Operators + Building Staff (operators first, then staff, with leftover output split evenly). Role tags use the suffixes `|civic`, `|permit`, `|staff` and `|operators`.

The keybind is enabled by default (`ROLE_KEYBIND_ENABLED = 1` in `settings.txt`): with an office building window open, the `BUILDING_MIRROR` key (T by default) cycles default -> Civic -> Permits -> Building Staff -> Vehicle Operators -> default. Set it to `0` if T conflicts with another mod.

### DLC5 (space programme) compatibility

DLC5 reuses existing building and vehicle types, so a few cases need explicit handling:

- **Mission Control** is typed as an Airplane Tower and the **Space University** as a University. With `EXCLUDE_SPACE_FACILITIES = 1` (default) they generate no admin supply and cannot be marked, because they are launch/production facilities rather than municipal offices. Set it to `0` to let Mission Control act as a normal Airport Control Tower.
- **UFO bus station** (`DLC5_bus_station_ufo`) has a 5,000-passenger capacity, so it automatically requires `ceil(5000 / 250) = 20` Building Staff. No special case is needed.
- **Rocket parts and spacecraft** are `VEHICLETYPE_CONTAINER` vehicles. They are cargo payloads, not self-propelled vehicles, so they are skipped by the operator-cost calculation; the truck/train/ship carrying them is billed instead. This avoids double-counting and the large overcharge that raw container capacity (or DLC5 rocket parts) would otherwise cause.

The DLC5 checks use `Building_GetTypeIdent`, which is provided by the current game build. On an older build, set `EXCLUDE_SPACE_FACILITIES = 0` so the helper returns before calling that instruction.

This requires further testing and balancing. It seems to work, but I haven't tested it extensively :P Most importantly, inflation is properly taken into account only if you do not use any scripts, cheats or external tools to change the game date after you have enabled the script. In particular, you should set your starting year in the settings.txt file for correct inflation calculation and grace period. 

Binder icon by [url=https://www.freepik.com/free-photo/ring-binder-used-stored-documents_24998911.htm#from_view=detail_serie]Freepik[/url].
