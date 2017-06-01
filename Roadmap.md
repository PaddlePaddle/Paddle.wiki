open Chinese data and pre-trained models

- speech recognition
  - for privacy protection, we might want to provide the output from the first convolution layer, instead of the raw data.

- machine translation

- big unlabeled Chinese corpus for
  - word segmenter
  - language model

- text relevance data and models, users include
  - online reading
  - product search and recommendation
  - Q&A sites like Zhihu


Data Consortium

Limit the access of data:
- user programs read the data via a data API.
- prevents from sending the data out of Baidu Cloud (how?)

measure the quality of user-contributed data 
- by testing models trained using the data with a test data for each vertical domain like speech recognition.

PaddlePaddle itself:

- users can do RNNs conveniently, basing on the concept of sequence, accept variable-length data, no need for padding.
- efficient on training and inference of RNNs.