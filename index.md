### [maxbits](https://github.com/404maciej/101max/blob/master/_maxbits.ms)
* one-liners, snippets & overall simple programs
* I use them to speed up my workflow while working on games or animations

### [auto_rail](https://github.com/404maciej/101max/blob/master/auto_rail.ms)
* aligns an object with line anchor points
* divide segments and align vs normalize / align
* useful for making handrails with splines
* [watch preview](https://vimeo.com/144137276#t=3m53s) "101max"

### [castle_101](https://github.com/404maciej/101max/blob/master/castle_101.ms)
* procedural fantasy town generator for [Water-Home models](https://www.cgtrader.com/3d-models/exterior/cityscape/water-town)
* create your own, personalized version of Water-Town in seconds
* [watch preview 1](https://youtu.be/pFi14luGCQ8)
* [watch preview 2](https://youtu.be/qMVJWGAHIOo)
* [interface](https://cloud.githubusercontent.com/assets/8144040/16122609/09bfe746-33e8-11e6-8fd7-5b301cfae64d.jpg)

### [clear_cut](https://github.com/404maciej/101max/blob/master/clear_cut.ms)
* auto-assign random smoothing groups across all faces 
* assign smoothing groups different to neighbors
* make an object or selected faces coarse
* reset smoothing groups on all or only selected faces (• - switch)
* use it instead of auto-smooth to create a coarse object where auto-smooth 
  assigns same smoothing groups to faces sharing the same vertex which results
  in a crease after adding a turbosmooth
* brute force method
* [watch preview](https://vimeo.com/144137276#t=0m3s) "101max"

### [colorific](https://github.com/404maciej/101max/blob/master/colorific.ms)
* adjust wirecolor en masse i.e. color & grade object hierarchies automatically
* universal, easy to use colorizer
* [watch preview](https://youtu.be/sjU91T5Cp0A)

### [cray-z](https://github.com/404maciej/101max/blob/master/cray-z.ms)
* short for "crayon for zbrush"
* max to zbrush pipeline plugin
* divides all in-scene meshes according to multimaterial ids and exports newly created objects as separate files
* this way you can quickly and efficiently load .objs into separate layers in zbrush
* new plugin under development

### [hair-z](https://github.com/404maciej/101max/blob/master/hair-z.ms)
* short for "hair for zbrush"
* create geometrical hair from hair & fur modifier
* new max to zbrush pipeline plug under development
* [watch preview](https://youtu.be/5s1Dsvg8BcU)
* [info](https://cloud.githubusercontent.com/assets/8144040/26632713/4c9807e2-4611-11e7-8506-2b61fedf009a.png)

### [manage_3](https://github.com/404maciej/101max/blob/master/manage_3.ms)
* tree randomization and distribution
* manage trees en-masse in your scene
* distribute trees along target object's vertices
* distribute along path i.e. country lane, forest road
* [watch preview](https://vimeo.com/144137276#t=0m32s) "101max"
* [interface](https://cloud.githubusercontent.com/assets/8144040/11170300/49c8da84-8bd0-11e5-83ef-c4c9eec14927.jpg)

### [master_snap](https://github.com/404maciej/101max/blob/master/master_snap.ms)
* snap two arrays of objects to each other based on their proximity
* parent arrayA to arrayB
* [watch preview](https://vimeo.com/144137276#t=3m23s) "101max"

### [mix-list](https://github.com/404maciej/101max/blob/master/mix-list.ms)
* write target biped's mixer tracks into a text file along with animation ranges
* the text file is located inside the scene folder
* feed the character data along with the text file into the engine
* ###-### clipName
* [watch preview](https://youtu.be/68exfXnZipo)

### [rad_mat](https://github.com/404maciej/101max/blob/master/rad_mat.ms)
* assign same random material across all group members
* assign a different random material to each individual member of the same group
* assign same random material to objects based on their distance from each other
* define source materials by defining material editor slot ranges 1-2 to 1-24
* i.e. use this script to apply a random material to hundreds of /groups of objects/
* [watch preview](https://vimeo.com/144137276#t=1m23s) "101max"

### [soft_mat](https://github.com/404maciej/101max/blob/master/soft_mat.ms)
* adjust round corners scene-wide
* iterate through multi/sub-object material list
* use material ID channel value to grade material softness
* i.e. multiply final round corners value by Material Channel ID: 0 - sharp, 1 - rough, 7 - soft, 15 - very soft
* [watch preview](https://vimeo.com/144137276#t=4m27s) "101max"

### [spectrum](https://github.com/404maciej/101max/blob/master/spectrum.ms)
* compute distance between two anchors in an object (i.e. the object is not to scale)
* define target distance / real measurements of the object
* define the ratio between target and source objects
* rescale the object locally or rescale entire scene
* use imaginary units instead of scene units
* [watch preview](https://vimeo.com/144137276#t=6m05s) "101max"

### [stellar_101](https://github.com/404maciej/101max/blob/master/stellar_101.ms)
* parametric solar system model
* can be used to showcase a starship as in [this video](https://vimeo.com/40504508#t=0m5s)
* [watch preview](https://youtu.be/c-1Hls8C4uo)
* [interface](https://cloud.githubusercontent.com/assets/8144040/16446460/fbd3b27a-3de7-11e6-8483-4f610972795b.png)

### [time_out](https://github.com/404maciej/101max/blob/master/time_out.ms)
* render diffuse and ambient occlusion (via material override) passes consecutively in mental ray
* i.e. about to leave work and you need a preview render the next day without having to go through config - just hit time_out and leave
* limited usability plugin

version: I used Max 2013 for the most part
disclaimer: I wrote the above with a specific task in mind - they might require tweaking to become useful to others