Assumptions:
* Using Inception Features
* Evaluated using attalos.evaluation.evaluation.py

**Dataset Codes**

|Code|Name|
|---|---|
|IA|IAPRTC-12|
|ESP|ESP Game|
|VG|Visual Genome|



**Single Corpus**

|Approach|Train|Test|wordvecs|Precision|Recall|F1|Network|Epochs|
|---|---|---|---|---|---|---|---|---|
|MSE|IA|IA|Glove|0.2131|0.1306|0.1619|2048,1024,200|240|
|NegSamp-Fixed|IA|IA|w2v|0.282|0.216|0.163|2048,1024,200|240|
