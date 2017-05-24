## What has been done

Found Datasets (created wiki page [here](https://github.com/HPI-DeepLearning/PlaceRecognizer/wiki/Image-Dataset-Sources)):
 - [Oxford Building Dataset](http://www.robots.ox.ac.uk/~vgg/data/oxbuildings/): 5k images, semi-sorted, no BBs
 - [Oxford Paris Dataset](http://www.robots.ox.ac.uk/~vgg/data/parisbuildings/): 500-1k images, sorted by landmark, no BBs
 - [Paris500k Dataset](http://www.vision.rwth-aachen.de/page/paris500k): 501356 images in total, cralled from flickr, 10 different building labels
 - [LabelMe](people.csail.mit.edu/brussell/research/LabelMe/): has per-pixel labels (-> BB extraction via script possible)
 - [MIT Scene Parsing Benchmark](http://sceneparsing.csail.mit.edu/): semi-useful per-pixel labels (Buildings are often too big / cropped on images)

Discussion:
 - Restrict images to dailight only? (many photos found on google images, e.g. Brandenburger Tor, are taken at night)
 - Image synthesis - generate test images manually
  --> use for pre-training to aid model training
  --> Arthur: 3D renderings / Martin: photogammetry
 - Fabian: found a thesis: memory efficient database for mobile image search --> research how its done, anything we can use? 
--> Here is the link to the thesis: [Memory-efficient image databases for mobile visual search](https://drive.google.com/file/d/0B05praa_NLuYTGwwLVRMRnY2RGM/view)
--> A link to his page: [David M. Chen](https://sites.google.com/site/chenmodavid/mobile-visual-search)

Network Training approach:
 1. General training e.g. imgnet
 2. Train especially on "is there a building"
 3. specific training e.g. for berlin (hand annotated images?)

## Next steps

1. Reserach mxnet SSD in detail
2. How to build image dataset:
   * --> 6a) test segmentation - background versus building / search class "building" - test with images
   * how to generate BBs?
   * image synthesis
   * goal: pretraining
   * MaskRCNN?

Who:
* Adrian: Labels to BB (LabelMe dataset)
* Arthur: test SSD with pictures
