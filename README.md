Simons Observatory Map Catalog
==============================

MapCat is maintained in [LightcurveDB](https://github.com/simonsobs/lightcurvedb). Version 2 of this distribution installs LightcurveDB with its map-processing dependencies. The implementation and tests for new installations live in that repository.

Install `lightcurvedb[map-tools]`, configure the backend, and run `lightcurvedb-setup`. The `actingest`, `updatesky`, `mapcatreset`, and `mapcatmigrate` commands are supplied by LightcurveDB. See the [map catalog guide](https://github.com/simonsobs/lightcurvedb/blob/main/docs/mapcat.md) for database settings and native record access.
