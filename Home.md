**Riak TS** (http://docs.basho.com/riak/ts) is a distributed NoSQL database optimized for time series use cases. Although Riak TS is based on Riak KV (http://docs.basho.com/riak/kv), you interact with Riak TS via tables, rows, and columns. This wiki will walk you through the basics of Riak TS data modeling and then move on to providing practical guidance on how to model for a variety of common use cases.

**Note**: Having a running instance of Riak TS when reading through these documents will be useful if you want to get hands on experience with data modeling and querying Riak TS. If you haven't already installed Riak TS please see appendix [**A. Installing Riak TS**](https://github.com/cvitter/Riak-TS-Data-Modeling/wiki/A.-Installing-Riak-TS).

If you are new to Riak TS I would suggest reading each of the following sections in order as the concepts build on each other to give you both a theoretical and practical understanding of best practices around data modeling:

1. [**Data Modeling Basics**](https://github.com/cvitter/Riak-TS-Data-Modeling/wiki/1.-Data-Modeling-Basics)
1. **How Partition Keys Work**
1. **Selecting the Right Key**
1. 