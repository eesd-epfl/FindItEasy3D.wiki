Welcome to the FindItEasy3D wiki!

# Code description
FindItEasy3D is an algorithm developed in [Rhino.Pyton](https://developer.rhino3d.com/guides/rhinopython/what-is-rhinopython/#where-can-you-use-python-in-rhino) which makes use of a 3D model of a masonry structure developed in [Rhino](https://www.rhino3d.com/) to generate an input file compatible with structural analysis software.

# How to use it


# List of compatible software
The current version of the algorithm provides the input file for [LiaBlock_3D](https://doi.org/10.1080/15583058.2018.1509155) a software for the analysis of collapse mechanisms of masonry structure.

# Benchmarks
In order to verify the reliability of the algorithm, different case studies have been tested. The results obtained through the algorithm are consistent with those calculated manually, in terms of both load collapse multiplier and predicted failure mode. Thus, the algorithm is able to correctly detect all the contact interfaces drawn in the 3D model in Rhino. 
<p align="center"> <img
src="https://user-images.githubusercontent.com/51320592/58894990-45ef5b00-86f3-11e9-818e-da53fa47fda9.jpg" width="850" /> <\p>
<p align="center">
<i>Wall panel specimen S23: Rhino_3D model (left), LiABlock predicted failure mode (right)</i>

# Acknowledgements

We are grateful to Prof. [Francesco Portioli](https://www.docenti.unina.it/#!/professor/4652414e434553434f2050414f4c4f20414e544f4e494f504f5254494f4c49505254464e433732503137483739334c/riferimenti) (University of Naples Federico II) for his technical support in using LiABlock_3D and for providing us with examples of input file allowing us to validate the script.

