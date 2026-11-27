# offices-generate-money
Useful Offices Mod for Workers and Resources: Soviet Republic.

Most important changes: Vehicles now also need services, depending on their class and resource capacity. The civilian demand for services has been decreased.

This mod aims to give office buildings some actual use. With this script each city hall generates some amount of services. Services work as a kind of consumer good, needed by your citizens. If you do not have enough of them, you have to import them, on the other hand, if you generate excess services, you can export them abroad and make money.

In order to activate this mod, click on the Scripts button on the left hand side of the screen and choose the version you prefer (trading in rubles, in dollars, or both of them). You can also turn the script off.

### Office role markers (prototype)

A finished office building can be re-tasked so its admin services feed a chosen bucket:

- **Civic Office** - its supply counts toward civic needs.
- **Maintenance (Permit) Office** - its supply counts toward construction permits.

Select the building, open the Scripts menu, and launch the matching marker. "Clear all office role markers" removes them. Markers are stored in the building's custom tag, which the game saves in `buildings_game.bin`, so they survive saving, reloading, and stopping/restarting the mod. A marker is lost only if you quit without saving, load an older save, or demolish and rebuild the building.

The markers apply to finished City Halls, Secret Police, Party HQ, Technical Universities, Police Stations and Airplane Towers. Other buildings generate no admin supply, so marking them has no effect.

There is also an optional keybind prototype (`ROLE_KEYBIND_ENABLED = 1` in `settings.txt`): with an office building window open, the `BUILDING_MIRROR` key (T by default) cycles default -> civic -> permit -> default.

This requires further testing and balancing. It seems to work, but I haven't tested it extensively :P Most importantly, inflation is properly taken into account only if you do not use any scripts, cheats or external tools to change the game date after you have enabled the script. In particular, you should set your starting year in the settings.txt file for correct inflation calculation and grace period. 

Binder icon by [url=https://www.freepik.com/free-photo/ring-binder-used-stored-documents_24998911.htm#from_view=detail_serie]Freepik[/url].
