# P_body wiki

Hypertext PreProcessor or PHP as its more commonly known is an incredibly popular language used by a large number of web developers
around the world, both Amateur and Professional. However, it is a language that has few machine learning libraries. This is a lamentable
situation given that machine learning is currently a frontier field in computer science and has much to offer to web developer community.
It is of great importance that PHP is able to provide software for developers that is not only effective but also accessible and easy to use,
in the spirit of the language itself. P_body aims to do this and allow back-end web-developers to better manage their data and content, tasks
the language is already suited to. 

## Using two-dimensional arrays to map out Deep FeedForward Neural Networks.

Depth is problem with many neural network libraries in web development. Most custom-built neural networks have a fixed set of integer arguments, with each integer detailing representing the number nodes at a given layer. This is problematic as while it means that developers can have an easy time using them, they are restricted in how they can scale them. It is important that developers have flexibility in networks they design and build to more efficently process large quantities of data. P_body solves this problem of depth by taking an array of integers as an argument instead of a fixed length number set. Each Integer is mapped out into a layer of nodes with the value representing the number of nodes in each layer. The array is mapped out from first to last index. This means that the value of the first index in the arguments array represents the number of input nodes, while the value of the last index represents the number of outputs nodes with all values in between representing the number of hidden layers.

