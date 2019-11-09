# What is Neural Information Retrieval
Neural Information Retrieval is the application of shallow or deep neural networks to Information Retrieval tasks. Neural information retrieval highly relies on the dimensionality reduction capability of Neural Networks. 

Auto encoding techniques have proven this by letting the neural networks to learn the generic vector encodings of any kind of data through both supervised and unsupervised manner. Transfer learning inspired by a similar idea is now a foundational process in training deep neural networks.

# Why is Neural Information Retrieval
Traditional Information Retrieval systems required problem-specific feature engineering. The software architecture is highly reliant on the type of data the system is processing. This reduced the adaptability of the existing system to new kinds of data. This also demands both time and resources being spent on workarounds for adaptability. 

With pre-trained Deep Learning models, it is now an easy task. All you need to do is, encode each data you have with a pre-trained ML model into its latent vector and send it to AquilaDB along with the metadata description of that vector. Once you have done indexing enough data, you can send your query vector to AquilaDB to retrieve similar vectors along with their metadata. This way, you get a highly flexible system that exposes a unified API interface for all kinds of data.

![neural information retrieval process](https://user-images.githubusercontent.com/19545678/68528845-fa824e00-031d-11ea-8988-04299ec37d54.png)
