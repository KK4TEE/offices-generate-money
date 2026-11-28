# offices-generate-money
Useful Offices Mod for Workers and Resources: Soviet Republic.

Most important changes: Vehicles now also need services, depending on their class and resource capacity. The civilian demand for services has been decreased.

This mod aims to give office buildings some actual use. With this script each city hall generates some amount of services. Services work as a kind of consumer good, needed by your citizens. If you do not have enough of them, you have to import them, on the other hand, if you generate excess services, you can export them abroad and make money.

In order to activate this mod, click on the Scripts button on the left hand side of the screen and choose the version you prefer (trading in rubles, in dollars, or both of them). You can also turn the script off.

### Service categories

The bureaucracy system has five supply buckets and four demand categories:

| Category | Demand source | Default office supply |
|---|---|---|
| **Vehicle Operators** | Vehicle operating overhead | Airplane Tower |
| **Building Staff** | Passenger-station attendants | Airplane Tower |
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

The markers apply to finished City Halls, Secret Police, Party HQ, Technical Universities, Police Stations and Airplane Towers. Other buildings generate no admin supply, so marking them has no effect.

Default routing (used when no marker is present): City Hall -> Reserve; Party HQ and Secret Police -> Civic; Technical University and Police Station -> Permits; Airplane Tower -> Vehicle Operators + Building Staff (operators first, then staff, with leftover output split evenly). Role tags use the suffixes `|civic`, `|permit`, `|staff` and `|operators`.

The keybind is enabled by default (`ROLE_KEYBIND_ENABLED = 1` in `settings.txt`): with an office building window open, the `BUILDING_MIRROR` key (T by default) cycles default -> Civic -> Permits -> Building Staff -> Vehicle Operators -> default. Set it to `0` if T conflicts with another mod.

This requires further testing and balancing. It seems to work, but I haven't tested it extensively :P Most importantly, inflation is properly taken into account only if you do not use any scripts, cheats or external tools to change the game date after you have enabled the script. In particular, you should set your starting year in the settings.txt file for correct inflation calculation and grace period. 

Binder icon by [url=https://www.freepik.com/free-photo/ring-binder-used-stored-documents_24998911.htm#from_view=detail_serie]Freepik[/url].
