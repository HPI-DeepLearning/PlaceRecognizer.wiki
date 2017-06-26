Torben + Arthur:
 - Added "none" class with uninteresting buildings + train on network: works well to reduce false positives, but fernsehturm   stays problematic (false positives, low mAP in general)  
 - By now we have 1000 annotated images per class, 900 a  re used for training and 100 for validation  
  
Ideas:
 - Visual Backprop tool to visualize what is leaned as "Fernsehturm" (mitarbeit von uns? --> Christian)
    Auf basis von einem Bild bekommt man zurück 
 - Use MX-Net internal data augmentation? (flip, random crops, color value shifting...?)

Adrian:
 - Uses ResNet 101 for SSD
 - Network structure is built, now working on training it
Ideas:
 - Eventuell eher ResNet18 benutzen - weniger layers, einfacher
 - Inception geht nicht mit binary
 - von caffee aus nachbauen, parameter vom original paper übernehmen?

Martin:
 - Ist am Bauen der Grundrahmen der App auf Basis der existierenden prototype (auswahl von Fotos)

Fabian:
 - Hat dev environment für android app installiert, merke: das installieren und bauen braucht lange
 - App scheint im Emulator nicht zu funktionieren

Next tasks:
 - Adrian: weiter arbeit am resnet+ssd trainieren richtige parameter finden, eventuell resnet 18 verwenden
 - Visual backprop: mxnet callback der jede iteration gerufen wird, der forward pass durchs netzwerk macht, dnan output rausgreifen und bild visualisieren
 - analytics: false positives vor/nach none classe -- mehr metriken (false positives false negatives true positives true negatives - siehe 8. stanford vorlesung
 - Fernsehturm mAP verbessern: mehr testdaten / varianz reinbringen: funkturm z.B.? stuttgarter fernsehturm?
 - Fabian und Martin: Android App
 - Christian: refernzpaper für uns
 - Arthur: ggf nvidia-docker
