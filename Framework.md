The vision system used by the [unball](https://github.com/unball) team uses its own computer vision framework. This page provides information about how this framework works and how to use it.

### Table of contents:
1. [About](#About)
2. [How it works](#How-it-works)
3. [How to use it](#How-to-use-it)
4. [Examples](#Examples)

# About the framework <a name="About"></a>

The purpose of the framework is to provide a simple, highly customizable interface for the implementation of multiple object tracking algorithms.

# How it works <a name="How-it-works"></a>

The framework consists of three steps: segmentation, identification and tracking. Both the segmentation and identification steps work by keeping lists of implemented algorithms. These algorithms are to be implemented by the user, and may be vastly different. The framework requires only that they follow a determined structure, that will be described ahead. This structure is, of course, extensible.

The *segmentation* step requires an algorithm that operates on the raw image given to the framework, and produces another image as the output.

The *identification* step requires an algorithm that operates on the output of a segmentation algorithm, and produces information about the object(s) whose position(s) are being identified.

In the *tracking* step each tracked object takes the results from a given identification algorithm uses it to track itself.

# How to use it <a name="How-to-use-it"></a>

*Comming soon!*

# Examples <a name="Examples"></a>

*Comming soon!*