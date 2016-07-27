# Goal

What happens when you take [Visual Genome](https://visualgenome.org/) localizations and run them through the [Inception](https://www.tensorflow.org/versions/r0.9/tutorials/image_recognition/index.html) model? 

# Set Up

We first take a look at the known [labels in the Visual Genome dataset](https://github.com/dooleys/attalos/blob/master/analysis/localization/labels/vg_labels.txt) and in the [inception-v3 labels](https://github.com/dooleys/attalos/blob/master/analysis/localization/labels/imagenet_synset_to_human_label_map.txt). We use [this script](https://github.com/dooleys/attalos/blob/master/analysis/localization/labels/compute_label_intersection.py) to compute the intersection of the two sets. The final computed [set](https://github.com/dooleys/attalos/blob/master/analysis/localization/labels/label_intersects.txt) of intersections has cardinality 5,419.

This means that we can now look at all regions in the Visual Genome set that have one of these 5,419 labels and then feed those through the Inception Model. (And by the way there are more than 1,000,000 regions that satisfy this condition.)

# Results

Well the results are not that promising. It's hard to give statistics on the efficacy of this system so we'll just present some generalizations. 

Consider [this](https://cs.stanford.edu/people/rak248/VG_100K_2/1.jpg) image from the Visual Genome dataset. 
![alt text](https://cs.stanford.edu/people/rak248/VG_100K_2/1.jpg).

#### We see that sometimes the inception model works well:  
![alt text](https://github.com/dooleys/attalos/blob/master/analysis/localization/images/works.png)  
The Visual Genome project tagged that image as `jacket` and the inception model classifies it as `sweatshirt` which is pretty good. 

#### We see that sometimes the inception model is bad, for instance on this small image:  
![alt text](https://github.com/dooleys/attalos/blob/master/analysis/localization/images/small_fails.png)

#### And even other times, inception fails because people fail:  
![alt text](https://github.com/dooleys/attalos/blob/master/analysis/localization/images/bad_input.png)  
That region is tagged as `street`, which clearly is not the most salient feature in that image, though there is a `parking meter` in the scene.