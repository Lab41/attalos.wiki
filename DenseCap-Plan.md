###1. Run *DenseCap** 
_*Can replace DenseCap w/ another approach and follow similar steps_

* Ensure we can run stable versions of DenseCap in CPU and GPU mode
* run in [zerobrane studio](http://zerobrane.com) for debugging
* provide Docker container and document steps

###2. Gain basic understanding of DenseCap components

* implement CNN/RNN from scratch*
* impl. Neural Image Captions (NIC)*
* configure NIC code to compute *p( caption | image )* *

_*implement in Torch or TensorFlow_

###3. Evaluate DenseCap retrieval capabilities

* Configure Torch code to compute *p( caption | image )* for each region proposed by localization layer
* Design experiment
* ingest test data
* run experiment
* interpret/document results

###4. Extend/build on DenseCap or try a more novel approach (?)