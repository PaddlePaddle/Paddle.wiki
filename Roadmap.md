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

1. By the end of August, finish refactorization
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