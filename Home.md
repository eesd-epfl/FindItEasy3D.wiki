### Welcome to FindItEasy3D, a geometry generator for 3D simplified micro models for masonry structures

FindItEasy3D is an algorithm developed in [Rhino.Pyton](https://developer.rhino3d.com/guides/rhinopython/what-is-rhinopython/#where-can-you-use-python-in-rhino) which makes use of a 3D model of a masonry structure developed in [Rhino](https://www.rhino3d.com/) to generate an input file for detailed micro-models using various structural analysis packages.

# Why do we develop this code?
As computational power increases the analysis of 3D simplified micro-models of entire masonry buildings becomes increasingly feasible. In simplified micro-models, the blocks are modelled as individual units while the mortar joints are represented by interfaces or zero-length springs. Rhino allows to create the geometry of such 3D models relatively easily and fast. What is missing is an algorithm that transforms the geometric model into a finite element or discrete element model that can be analysed with common structural analysis programs. 

# List of compatible structural analysis programs
The current version of the algorithm provides the input file for the following structural analysis programs:
* [LiaBlock_3D](https://doi.org/10.1080/15583058.2018.1509155) software for the analysis of collapse mechanisms of masonry structure.
* [3DEC](https://www.itascacg.com/software/3dec) software for three-dimensional numerical modeling for masonry
* [OpenSees](http://opensees.berkeley.edu/) software framework to simulate the performance of structural systems subjected to earthquakes (coming soon)



# How to use it
In order to run the algorithm, it is only necessary to download and install [Rhino](https://www.rhino3d.com/), FindItEasy3D does not require to instal any other external library.
In order to generate the required input file, it is necessary to:
1. Draw the model in Rhino
1. Run the code in Python.Rhino

## Draw the model in Rhino
To create the geometrical model of your structure in Rhino, the user has to follow these instructions:
* Use only "Box element" to draw the model 
* Build the structure as an assemblage of rigid blocks
* Draw the model in _mm._ _cm._ or _m._ 
* Don't use "mirror" or "rotate" command
* Use only one layer 

### Example model in Rhino
This example has the purpose to show the right and fastest way to draw your model in Rhino. Although its simplicity, the following example shows how to efficiently use some of the most useful commands like: "ArrayLinear", "BoxEdit","Copy" and "Move".
  
<p align="center"> <img src="https://user-images.githubusercontent.com/51320592/60333770-2ec22700-999a-11e9-8bef-6c4abeb401e9.gif" width="600" /> <\p>

## Run the code in Python.Rhino
Once the model is ready, the user simply needs to write "RunPythonscript" in the command bar and select "FindItEasy3D" in the proper folder. Doing so the algorithm will directly start, asking for the used unit of measure, where the user has to type according to its drawing "mm", "cm", "m". 
At this point, the algorithm will print in the command line the total number of blocks detected and the contact interfaces for each plane. In the end, FindItEasy3D will create the input file for the implemented structural analysis program, stored in the same folder of the algorithm. 

# Structure of the code
The code comprises the following main blocks:

1. __Extract geometrical information from the Rhino model__
   1. Select all the "Box type" elements
   1. Assign an ID to each block 
   1. Explode the selected blocks 
   1. Extract dimensions, centre coordinates and volume 
 1. __Find contact pairs ID for all the faces for each block__   
    1. Define contact pairs for the faces in xy-plane
    1. Define contact pairs for the faces in yz-plane
    1. Define contact pairs for the faces in xz-plane
  1. __Define and sort the coordinates of all the detected points__  
     1. Define and sort the contact points for each contact pair
     1. Define and sort the vertices coordinates
   1. __Generate the input file__  
      1. LiaBlock_3D input file
      1. 3DEC input file



# LiaBlock3D
## Input file 
FinditEasy3D will generate a text file named "LiAInputFile.txt". The software under consideration requires an excel file with all the geometrical information about the model. In order to have a compatible input file, the user has to simply copy and paste all the data in the text file in an excel sheet, after this, it is necessary to use "Find and Select" command to change "&" symbol with "'". Doing so it will be possible to build and run your model in LiaBlock3D, for further information about the use of the software please follow its [manual](https://github.com/eesd-epfl/FindItEasy3D/blob/master/LiaBlock3D/Manual/LiABlock_3D%20Getting%20started.pdf)
      
## Benchmarking of the code
In order to verify the reliability of the code to derive the correct structural model, different examples already tested and published in [1] are here reproduced.

<p align="center"> <img
src="https://user-images.githubusercontent.com/51320592/60103480-f46d4580-975f-11e9-9a32-902b1406ecc8.jpg" width="850" /> 
<\p>
<p align="center">
<i> In-plane loaded masonry walls - Example 4 (left), Example 6 (right) </i>

<p align="center"> <img
src="https://user-images.githubusercontent.com/51320592/60175851-05c45980-9815-11e9-8362-4189a25a9c78.jpg" width="550" /> 
<\p>
<p align="center">
<i> Wall panel with one side wall - Example S12 </i>

<p align="center"> <img
src="https://user-images.githubusercontent.com/51320592/60175941-3c9a6f80-9815-11e9-9ff7-2bcc2e77ba22.jpg" width="550" /> 
<\p>
<p align="center">
<i> Wall panel with two side wall - Example S23 </i>

The results obtained through the algorithm are equal with those calculated manually, in terms of both load collapse multiplier and predicted failure mode. Thus, the algorithm is able to correctly detect all the contact interfaces drawn in the 3D model in Rhino. 

[[1] Limit analysis of 3D masonry block structures with non-associative frictional joints using cone programming](https://www.sciencedirect.com/science/article/pii/S0045794914001540)

##  Acknowledgements

We are grateful to Prof. [Francesco Portioli](https://www.docenti.unina.it/#!/professor/4652414e434553434f2050414f4c4f20414e544f4e494f504f5254494f4c49505254464e433732503137483739334c/riferimenti) (University of Naples Federico II) for his technical support in using LiABlock_3D and for providing us with examples of an input file allowing us to validate the script.

# 3DEC
As already anticipated, FindItEasy3D gives as output a text file containing all the information about the geometry of the model compatible with 3DEC software. The above-mentioned file is named "3DECInputFile" and stored in the same folder of the algorithm. In the following, it is possible to find an example of the algorithm applied to a structure composed by:
* 1340 Block Elements
* 9360 Contact interfaces        

<p align="center"> <img
src="https://user-images.githubusercontent.com/51320592/60419872-9967a280-9be6-11e9-9f18-46e1861a3d64.JPG" width="850" /> 
<\p>
<p align="center">
<i> Example structure: model in Rhino6 </i>

<p align="center"> <img
src="https://user-images.githubusercontent.com/51320592/60419749-573e6100-9be6-11e9-9b25-90ac4ed95813.PNG" width="850" /> 
<\p>
<p align="center">
<i> Example structure: model in 3DEC </i>