# Segment A City

This collection of scripts is what I am using to process early 1900s Manhattan survey imagery into 3D models in an attempt to create a moderately realistic base layer showing Manhattan in the 1920s

[![The resulting city](readme/screenshots/opening.webp) Interactive viewer (note: heavy on GPU resources)](https://petergeneric.github.io/manhattan-3d-map-1920/)



## Source Data

The source data for this project is the G.W. Bromley and Co "Atlas of the city of New York Borough of Manhattan", a 5 volume set showing the individual buildings and their heights in Manhattan in the early 1900s.



- [Volume 1](https://archive.org/details/atlas_city_of_new_york_manhattan01phil/page/n1/mode/2up)


## 2025: Initial Approach

The general approach of this project is:

1. Extract the individual Plates from the book
2. Analyse each plate with Segment Anything. Firstly, do this against the overall Plate to identify city blocks
3. Use a custom editor to fixup issues with the Segment Anything results
4. Next, extract smaller per-block sub-images and then run them through Segment Anything to produce building outlines
5. Perform correction on these (given the larger volume, the goal is to automate this step as much as possible)
6. Extrude the 2D building shapes into 3D (with height data initially randomly selected, but the goal is to extract height data annotated within the Atlas)
7. Stitch the blocks together, placing them in their correct location per the EPSG:2263 (NY State Plane) projection

## 2026: Revised Approach

Starting in late 2026, I decided to try using vision-capable LLMs to trace the Walter Bromley plates, and this produced much better results.

I extracted building height labels with a combination of OCR (to detect text-like elements), then bucketing of visually similar text outlines, combined with a lengthy automated and manual review process. This produced values like "4" (4 stories), "5S" (5 stories, bottom level is a shop), and "8BS" (8 stories, basement and with shops on the ground floor).

### Street Network

One of the main flaws with the original approach was the street network - due to slight plate/block misalignments (particularly due to warping in the original paper atlas), using the space between blocks as roads was troublesome. I realigned based on modern street centrelines, used street width data on a number of streets, and double-checked against the streets that appear on the atlas, and in aerial composites from the period.

### Viewer: Additional Details

I then added illustrative enhancements to the viewer to bring a bit more life to the city:

1. *Procedural facades* to give them more detail (this is illustrative based on pictures from the time period). This also includes simple interior shaders to give the impression of depth to buildings, and window coverings of various types and degrees of open.
2. *Building Replacements* for well-known buildings (flat-iron, woolworth building, churches, power plants)
3. *Bridges:* modelled broadly based on historical data, and placed as best I could into the street network (this is still a limitation, and the source data I found is somewhat lacking here)
3. *Trees:* some placed based on aerial outline, with trees in parks and other green spaces randomly allocated
4. *Topography:* I could not find publicly accessible height map data for Manhattan at this time. The data I have is, as a result, currently a combination of modern heightmap data and the low-granularity per-intersection heightmap available from the Walter Bromley atlases.
5. *Inhabitants:* Pedestrian, horse, car, train, trolleycar, and boat pathings (with no collisions)
6. *Parks:* for smaller parks, these are visually traced from the Walter Bromley atlas
7. *Sidewalks:* the atlas does hold sidewalk data, however tracing it was too intensive so I have mostly derived it from street data. This is the greatest weakness currently, and I still need to improve the sidewalk size and placement data.
8. *Street Scenes:* I added a few street scenes - ice delivery, knife sharpening, news stands, etc.
9. *Businesses:* I generated shopfronts, using names of actual businesses from the 1924 directory. Placement of businesses on the map is illustrative.
10. *Soundscapes:* I added some basic sounds to make the city feel a little more alive.

## Screenshots

![Editor for correcting segmented data](readme/editor-screenshot.jpeg)

![Initial city block output](readme/extrusion.jpeg)

![Extruded, textured, procedural enhancements](readme/screenshots/overview.webp)
![Extruded, textured, procedural enhancements](readme/screenshots/reverse.webp)
![Extruded, textured, procedural enhancements](readme/screenshots/shops.webp)

![Flyover resolution in situ](readme/screenshots/city.webp)


