##Introduction

The Java Resource Generator (JRGEN – pronounced “jur-gehn”) is a utility that can create instances of Java Bean style objects, and populates them with random data. The purpose of this document is to show its capabilities through various examples. Before you begin, we strongly suggest that you download the [example project](https://github.com/itsajskid/jrgen-examples), which contains all of the source code this document references.

We also assume the user has an understanding of JavaScript Object Notation (JSON). If not, there are primer’s available all over the internet. JSON pretty much serves the same purpose as XML in a lot of cases, but it is much simpler to read and understand.

Although we do not discuss the architecture or various points to customize and extend JRGEN in this document, it would be help (but is not required) to understand how Jackson’s JSON libraries work. JRGEN relies on Jackson behind the scenes for many of the libraries rich features. For the most common cases, you probably won’t need to know Jackson in depth, but some familiarity with it may help. We explicitly point out the parts of the document where Jackson specific features are being used.
