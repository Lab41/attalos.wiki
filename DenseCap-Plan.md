###1. Run/stabilize *DenseCap** in CPU and GPU modes (provide Docker container)
_*Can replace DenseCap w/ another approach and follow similar steps_

###2. Gain understanding

* run in zeroBrane studio for debugging
* implement CNN/RNN from scratch (in Torch)
* impl. Neural Image Captions
* configure NIC code to compute *p( caption | image )

###3. Configure DenseCap to run in retrieval mode

* by computing *p( caption | image )* for each region proposed by localization layer

###4. Evaluate DenseCap retrieval capabilities w/ experiment

* Design experiment
* ingest test data
* run experiment
* interpret/document results

###5. Implement in TensorFlow

* impl. localization layer from scratch _(this may take a while)_

###6. Extend/build on DenseCap or try a more novel approach
