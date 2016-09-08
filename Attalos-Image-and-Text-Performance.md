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

|Approach|Train|Test|Precision|Recall|F1|Network|Epochs|
|---|---|---|---|---|---|---|---|
|MSE|IA|IA|0.2568|0.1515|0.144|2048,1024,200|240|
|Negative Sampling..._Cannot Reproduce_? |IA|IA|0.3851|0.2767|0.2515|2048,1024,200|240|
|Negative Sampling - Fixed |IA|IA|0.282|0.216|0.163|2048,1024,200|240|
|Negative Sampling - JointOpt |IA|IA|0.4120|0.28995|0.340209|2048,1024,200|240|
|Fast Zero Tag|IA|IA|0.2708|0.2119|0.2165|2048,1024,200|240|
|Word Distribution Vectors|IA|IA|0.4644|0.3081|0.3455|2048,1168,1168,1168|220|
|MSE|ESP|ESP|0.3762|0.1967|0.2186|2048,1024,200|240|
|Negative Sampling|ESP|ESP|0.3933|0.2721|0.2665|2048,1024,200|240|
|Negative Sampling|ESP|ESP|0.3933|0.2721|0.2665|2048,1024,200|240|
|Fast Zero Tag|ESP|ESP|0.4017|0.2047|0.2437|2048,1024,200|240|
|Word Distribution Vectors|ESP|ESP||||||
|MSE|VG|VG||||||
|Negative Sampling|VG|VG||||||
|Fast Zero Tag|VG|VG||||||
|Word Distribution Vectors|VG|VG||||||

**Multi Corpus**

|Approach|Train|Test|Precision|Recall|F1|Network Description|Epochs|
|---|---|---|---|---|---|---|---|
|MSE|IA|ESP|0.0891|0.0969|0.0579|2048,1024,200|240|
|Negative Sampling-Fixed WV|IA|ESP|0.1008|0.0501|0.0359|2048,1024,200|240|
|NegSamp-FixWV/OptUnseenWV||||||
|NegSamp-OptWV|IA|ESP|0.1256|0.9195|0.1062|4096,2048|5k,noBN|
|Fast Zero Tag|IA|ESP|0.0641|0.0764|0.0501|2048,1024,200|240|
|MSE|VG|ESP||||||
|Negative Sampling|VG|ESP|0.1381|0.1097|0.0791|2048,1024,200|240|
|Fast Zero Tag|VG|ESP|0.0812|0.0854|0.0631|2048,1024,200|240|