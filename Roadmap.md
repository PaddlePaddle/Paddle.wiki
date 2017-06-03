## Open Chinese data and Pre-trained Models

Qi emphasized "differentiation from other tools" in the recent discussion. One of his suggestion is that we should consider also open datasets and pre-trained models in addition to source code.  In particular, we can open some Chinese datasets.  Following this suggestion, I tried to list datasets for some vertical domains.

- speech recognition
  - for privacy protection, we might want to provide the output from the first convolution layer, instead of the raw data.

- machine translation

- big unlabeled Chinese corpus for
  - word segmenter
  - language model

- text relevance data and models, users include
  - online reading (WeChat PengyouQuan, 
  - product search and recommendation
  - Q&A sites like Zhihu


## Data Consortium

When we asked Qi what's the next step after opening data, he was considering building a data consortium -- the users of our open data should contribute their data.  I don't quite understand how to build this positive feedback, and we didn't have time to ask for more details.  So here follows what I can think of:

1. Limit the access of data:
   - user programs running on Baidu Cloud read the data via an API.
   - we need to prevent users from sending the data out of Baidu Cloud (how?)

1. Contributing

   - measure the quality of user-contributed data 
     - by testing models trained using the data with a test data for each vertical domain like speech recognition.

## PaddlePaddle itself

### Refactorization (by August)

   - Purpose: make it easy to read, understand, and contribute
   - Purpose: improve usability
     - early error
     - clear hint messages
     - can express various models
     - efficient training and inference
   - Logical tiers need rewrite
     - memory management
     - device-accelerated numerical types
       - int8
       - float16
     - Tensor type (currently we have only Vector and Matrix)
     - math operations (x64, ARM, CUDA)
     - Variables and Function
     - Layers and Modules
   - Support PX2/3 and Volta
     - inference on PX2/3 via TensorRT
     - inference on PX2/3 natively
     - training on Volta & x64 servers
   - RNN
     - users can do RNNs conveniently, basing on the concept of sequence, accept variable-length data, no need for padding.
     - efficient on training and inference of RNNs.

### New Features (by November)

1. PaddlePaddle Cloud
   - Running on the cluster for Key State Lab
   - Dataset management
     - `paddle cp ./my_dataset /pfs/key-state-lab/public/yi_dataset`
     - `paddle chmod -R a+r /pfs/key-state-lab/public/yi_dataset`
   - Launching distributed training jobs
     ```
     paddle train deepspeech2.py \ 
       -trainers=100 -pservers=50 \
       -cpu_per_trainer=0.2 -cpu_per_pserver=0.1 \
       -gpu_per_trainer=2 -gpu_per_pserver=0
     ```
   - General way to launch (Hadoop, Spark, PaddlePaddle, etc) jobs
     ```
     kubectl job-config-file.yaml
     ```

1. Access PaddlePaddle Cloud from Jupyter Notebooks

   We will allow users to write a distributed program locally, and run it on the PaddlePaddle Cloud without the need to run above commands.  

   A locally running program

   ```python
   model = ...
   train(model, ...)
   ```

   A remotely running distributed training program
   ```python
   model = ...
   train(model, ..., paddle_cloud_access_token=abcd1234, paddle_cloud_nprocs=150)
   ```


## comments

- VGG ResNet GoogleNet 
- implement classical papers about classification, detection, segmentation
- metric learning for recognition (publish later, internal use first)
- deep speech 2
- NLP 

- easy preproducibility on Paddle Cloud
