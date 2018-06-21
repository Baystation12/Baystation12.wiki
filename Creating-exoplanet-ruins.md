_This guide will assume you have a working knowledge of the DreamMaker program and mapping in general._

Exoplanet ruins randomly spawn on exoplanets to make exploration a little or a lot more exciting, depending on the ruins spawned. This system is much faster and, in my opinion, easier than the overmap site system.

Each ruin only _needs_ two files: A .dm file defining the map_template (and likely an area), and a .dmm file holding the map itself.

## Set up
1. Move to the maps/random_ruins/exoplanet_ruins folder in DreamMaker
1. Create a .dm file in a new directory by modifying the path in the pop-up window <br>
![](https://i.imgur.com/NIxIMgn.png)
1. Navigate to the new folder and open guide.dm, then create a .dmm file in the same directory. Pick an appropriate size for the ruin you're making. The maximum acceptable size is 80x80, but most ruins should be much smaller.
1. Include the .dm file by clicking the box on the list, but don't include the .dmm.

## Defining the template and area
Now, let's take a look at the define. Mostly self-explanatory:
```
/datum/map_template/ruin/exoplanet/guide
    name = "example ruin"
    id = "example_ruin"
    description = "This is an example define for the exoplanet ruin system."
    suffixes = list("guide/guide.dmm")
    cost = 1
    allow_duplicates = TRUE
    clear_contents = FALSE
```

1. `id` must be unique.
1. `suffixes` assigns the provided .dmm file to the map_template
1. `cost` determines how much of the ruin loader's budget is spent on the ruin, if it's picked. Large ruins, or ruins that hold powerful items or enemies should cost more. Default of 1.
1. `allow_duplicates` determines if there can be multiple copies of the template spawned. Defaults to 1 (TRUE)
1. `clear_contents` will clear the area of any objects before it places it. Useful for things indoors, so you don't get any plants in your rebel base. Defaults to 0 (FALSE)

Once you've created the define, you'll probably want to create an area in the same file. The two vars you need are self-explanatory. If you don't create an area for your ruin, you run the risk of it spawning inside or clipping with a different ruin, and if either of them are using `clear_contents`, part of one or both of those ruins will be deleted.

_To save some trouble, you can use an icon_state from the base areas file - 'red', 'green', 'blue', 'yellow', etc._
```
/area/map_template/example
    name = "example ruin"
    icon_state = "red"
```

## Creating the template
With the defines set up, it's time to create the template. Move back to your .dmm file and start creating your map. There are a few special atoms you'll need to make use of:

_When you start, you should **replace** (Ctrl-Click) all of the space areas and turfs with template_noop._
* /area/template_noop - This area replaces itself with the area of the exoplanet it gets spawned on. Every tile that isn't **explicitly** of the ruin should have this area. (ex. you build a house. Inside, the walls and the garden outside should be area/map_template/example; everything else should be /area/template_noop)
* /turf/template_noop - Much like the area, this turf doesn't overwrite the host turf when it gets spawned. You can use this to genericise ruins across different planet types.


_An example of a completed template_<br>
![](https://i.imgur.com/VuakH8w.png)

## Assignment, Testing and Travis
Now that your defines and map are both finished, you need to tell the exoplanet defines that your template exists. Go to code/modules/overmap/exoplanets and you'll see desert.dm, garbage.dm, grass.dm and a few other planet types. Pick the ones that seem sensible for your new ruin and add your map template path (`/datum/map_template/ruin/exoplanet/guide`) to their `possible_features` list.

![](https://i.imgur.com/Kna5chK.png)

Now compile, load up your map and test! You may need to load the game multiple times to get the planet type you need. _For testing purposes, you can set your cost to 0.1 to basically guarantee that it will spawn._

Once you're happy with the results, it's time to make Travis happy with the results, too. You'll need to provide exemptions for the area you created, because it doesn't conform to the standards and rules established. This is unfortunately a rather fiddly process, but take a look at [this PR](https://github.com/Baystation12/Baystation12/pull/21890/files) for an example of what you might need to do. Areas with APCS, vents or scrubbers will need to **not** exempt themselves from those tests.

The test exemptions are located in these files:
* maps/overmap_example/overmap_unit_testing.dm
* maps/torch/torch_unit_testing.dm
* maps/~mapsystem/maps_unit_testing.dm
* maps/away_sites_testing/away_sites_testing_unit_testing.dm

Now you're ready to open your pull request and do battle with Travis! As always, ask in #coding if you need any assistance.