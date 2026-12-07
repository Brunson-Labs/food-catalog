# Food catalog

Prebuilt SQLite food databases for Macro Tracker. The app downloads the latest release from
`https://github.com/RobbinDuhBank/food-catalog/releases/latest/download/catalog.json`.

Each release contains `catalog.json` (file sizes and SHA-256 checksums) and the databases it lists.

## Sources and licences

- `usda.sqlite` is derived from USDA FoodData Central Foundation, SR Legacy and FNDDS data, public domain (CC0). [Source](https://fdc.nal.usda.gov/download-datasets/)
- `off.sqlite` is derived from Open Food Facts contributor data and is distributed under the [Open Database License 1.0](https://opendatacommons.org/licenses/odbl/1-0/). Individual contents are under the [Database Contents License](https://opendatacommons.org/licenses/dbcl/1-0/). [Source data](https://world.openfoodfacts.org/data) · [Terms](https://world.openfoodfacts.org/terms-of-use)

The databases are built with `scripts/build_food_catalog.py` in the app repository.
