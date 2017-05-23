## What has been done

Found Datasets:
 - [Oxford Building Dataset](http://www.robots.ox.ac.uk/~vgg/data/oxbuildings/): 5k images, semi-sorted, no BBs
 - [Oxford Paris Dataset](http://www.robots.ox.ac.uk/~vgg/data/parisbuildings/): 500-1k images, sorted by landmark, no BBs
 - [LabelMe](people.csail.mit.edu/brussell/research/LabelMe/): has per-pixel labels (-> BB extraction via script possible)
 - [MIT Scene Parsing Benchmark](http://sceneparsing.csail.mit.edu/): semi-useful per-pixel labels (Buildings are often too big / cropped on images)
 - **TODO**: Fassaden-datensatz mit per-pixel labels

Discussion:
 - beschränkung auf tag? nur auf bilder vom tag?
 - Image synthesis - fake daten generieren
  --> pretraining als leichter task um das lernen später einfacher zu machen
  --> Arthur: 3D renderings / Martin: photogammetry
 - Fabian: thesis: memory efficient database for mobile image search --> research how its done

Network Training approach:
 1. Allgemein vortrainieren
 2. Training auf building
 3. Spezifisches Training auf Berlin (-> hand annotiert?)

## Next steps

1. Reserach mxnet SSD in detail
2. Wie datensatz aufbauen:
   * --> 6a) test segmentation - hintergrund VS gebäude / search class building - testdaten einwerfen und schauen was bei rauskommt
   * how BB generieren?
   * image synthesis
   * goal: pretraining
   * MaskRCNN?

Who:
* Adrian: Labels to BB (LabelMe datensatz)
* Arthur: Test der Bilder mit SSD
