# The basics of adding a new building

## The essential
1. Add entry in `building/type.h` and update the count. This is the building ID.
2. Add entry in `building/model.c`. This defines building data such as cost, desirability, labor, etc.
3. Add entry in `building/properties.c` and update the count. This links the building with asset.

## Show in build menu
1. In `building/menu.c`, categorize it so it appears in build menu. Make sure to enable it as needed.
2. Add entries in `translation/translation.h`.
3. In `core/lang.c:lang_get_string`, associate the building ID with translation entry.
4. Add translation in `english.c` or other languages as needed. Missing translation crashes the game.

## Place the building
1. Add entry in `building/construction_building.c:add_to_map`.

## Set the building image
1. Add the building image to `building/image.c`

## Pop-up building info window
1. Add entry in `window/building_info.c:draw_background`. Implement the actual draw function in the corresponding file.

## Man the building
1. In `city/labor.c`, assign a labor category to the building.
2. In `building/figure.c`, create a function to spawn figures for the building, and invoke the function in `building_figure_generate()`. `spawn_labor_seeker` needs to be called in order to generate a labor seeker. This is still needed with global labor pool.

## Add city sound
1. In `sound/city.c` assign a sound channel to the new building type.

There goes the skeleton of a new building. Work your way to implement its functionality!