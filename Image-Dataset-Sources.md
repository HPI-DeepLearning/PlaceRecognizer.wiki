* [Cityscapes Dataset](https://www.cityscapes-dataset.com): per-pixel labels with names(!) (-> BB extraction via script possible), has buildings category, *needs registration and moderator approval*
* [Oxford Building Dataset](http://www.robots.ox.ac.uk/~vgg/data/oxbuildings/): 5k images, semi-sorted, no BBs
* [Oxford Paris Dataset](http://www.robots.ox.ac.uk/~vgg/data/parisbuildings/): 500-1k images, sorted by landmark, no BBs
* [Paris500k Dataset](http://www.vision.rwth-aachen.de/page/paris500k): 501356 images in total, cralled from flickr, 10 different building labels
* [LabelMe](people.csail.mit.edu/brussell/research/LabelMe/): has per-pixel labels (-> BB extraction via script possible)
* [MIT Scene Parsing Benchmark](http://sceneparsing.csail.mit.edu/): semi-useful per-pixel labels (Buildings are often too big / cropped on images)
* [Facade](https://ps.is.tuebingen.mpg.de/research_projects/facade-segmentation): This is one example of an facade dataset, but certainly not useful for us. The since nearly all of the image is covered in from the facade alone, the idea to use the per-pixel labels for implicit BB won't help much for building recognition among other scenery.