###1. Run *DenseCap** 
_*Can replace DenseCap w/ another approach and follow similar steps_

* Ensure we can run stable versions of DenseCap in CPU and GPU mode
* run in [zerobrane studio](http://zerobrane.com) for debugging
* provide Docker container and document steps

###2. Gain understanding of DenseCap and Torch (or Theano?)

* implement CNN/RNN from scratch
* impl. Neural Image Captions (NIC)
* configure NIC code to compute *p( caption | image )*

###3. Configure DenseCap to run in retrieval mode

* by computing *p( caption | image )* for each region proposed by localization layer
* deliver code

###4. Evaluate DenseCap retrieval and localization capabilities w/ experiment

* Design experiment
* ingest test data
* run experiment
* interpret/document results

###5. Implement in TensorFlow (?)

* impl. localization layer from scratch _(this may take a while)_
* impl. _retrieval-mode_ DenseCap 
* deliver code

###6. Extend/build on DenseCap or try a more novel approach (?)