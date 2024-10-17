This respository is about:

During COVID-19 pandemic, our team built a set of iterative search engines to help scientists, scholars to quickly search COVID-19 papers of their interest to help them to do their research.

Users instructions:

Users iput a keyword, and/or specify any similarity measures ( Euclidean, Jaccard, cosine, or any custom metric). Our tools gives all the articles in order of similarity. 

Kaggle competition:

It is a part of COVID-19 Open Research Dataset (CORD-19)

Dataset:

Over 29,000 scholarly articles available to the global research community. Our dataset includes 36,000 full text articles. 

Breakthrough:

1. Using PySpark distributed framework to efficiently handle big data,
2. Using NLP methods to process text data
3. Using K-Means clustering and similarity measure to find most relevant articles  

Result:

This search tool scales linearly with the number of articles in the corpus but suffers from some latency due to large computational and network communication overhead. 
