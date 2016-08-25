Assumptions:
* Using Inception Features
* Evaluated using attalos.evaluation.evaluation.py

** Dataset Codes **

|Code|Name|
|---|---|
|IA|IAPRTC-12|
|ESP|ESP Game|
|VG|Visual Genome|

**Single Corpus**

|Approach|Train|Test|Precision|Recall|F1|Network|Epochs|
|---|---|---|---|---|---|---|---|
|MSE|IA|IA||||||
|Negative Sampling|IA|IA||||||
|Word Distribution Vectors|IA|IA||||||
|MSE|ESP|ESP||||||
|Negative Sampling|ESP|ESP||||||
|Word Distribution Vectors|ESP|ESP||||||
|MSE|VG|VG||||||
|Negative Sampling|VG|VG||||||
|Word Distribution Vectors|VG|VG||||||

**Multi Corpus**

|Approach|Train|Test|Precision|Recall|F1|Network Description|Epochs|
|---|---|---|---|---|---|---|---|
|MSE|IA|ESP|0.0485|0.0463|0.0297|2048,1024,200|240|
|Negative Sampling|IA|ESP|0.0613|0.0290|0.0216|2048,1024,200|240|
|MSE|VG|ESP||||||