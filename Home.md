# FindItEasy3D
## Geometry generator for 3D simplified micro-models for unreinforced masonry structures

FindItEasy3D is an algorithm developed in [Rhino.Pyton](https://developer.rhino3d.com/guides/rhinopython/what-is-rhinopython/#where-can-you-use-python-in-rhino) which makes use of a 3D model of a masonry structure developed in [Rhino](https://www.rhino3d.com/) to generate an input file for simplified micro-models using various structural analysis packages.

### Main contributors

Giuseppe Sardano (EPFL),
Michele Godio (RISE, former EPFL),
Katrin Beyer (EPFL)

### Contact us

Do you want to contribute to the further development of this code? 
Let us know: michele.godio@ri.se, katrin.beyer@epfl.ch

# Why we developed this code
As computational power increases the analysis of 3D simplified micro-models of entire masonry buildings becomes more and more feasible. In simplified micro-models, the masonry units are modelled as individual blocks and the mortar joints are modelled as interfaces. Rhino allows you to create the geometry of such 3D block structures relatively easily and fast. What is missing is an algorithm that transforms the geometric model sketched in Rhino into a finite element or discrete element model that can be analysed with common structural analysis programs. 

# List of compatible structural analysis programs
The current version of the algorithm provides you with the input file for the following structural analysis programs:
* [LiaBlock_3D](https://doi.org/10.1080/15583058.2018.1509155), a software for the analysis of the collapse mechanisms of masonry structure, developed at the Naples University "Federico II" 
* [3DEC](https://www.itascacg.com/software/3dec), a software for three-dimensional discrete element modelling of masonry, developed by Itasca
* [OpenSees](http://opensees.berkeley.edu/) (coming soon), an open source finite element package containing a vast library of elements, some of which can be used for the analysis of simplified micro-models for masonry


# How to use it
In order to run the algorithm, you need to install [Rhino](https://www.rhino3d.com/). FindItEasy3D makes use of the internal libraries of Rhino only, and does not require the installation of any other external libraries.
In order to generate the input file of a block structure, you have to:
1. Draw the structure that you intend to analyse in Rhino
1. Run the algorithm via the Rhino command line

## 1. Draw the structure in Rhino
To create the geometrical model of your structure in Rhino, follow these instructions:
* Build the structure as an assembly of blocks
* Use only "Box element" to draw the blocks
* Draw the model in _mm._ _cm._ or _m._ 
* Don't use the "mirror" or the "rotate" commands
* Use only one layer to create the model 

### Example of a block structure in Rhino
This example illustrates the right and fastest way to draw a block structure in Rhino. Using commands such as "ArrayLinear", "BoxEdit", "Copy" and "Move" makes this task particularly simple and efficient! 
  
<p align="center"> <img src="https://user-images.githubusercontent.com/51320592/60333770-2ec22700-999a-11e9-8bef-6c4abeb401e9.gif" width="600" /> <\p>

## 2. Run the algorithm via the Rhino command line
Once the model is ready, you need to write "RunPythonscript" in the command line and select "FindItEasy3D.py" from the folder where the python file containing the algorithm is located. Doing so, the algorithm will start working directly, asking you for the used units: at this point type "mm", "cm", "m" in the command line according to what you have used in your drawing, and press enter. 
Once the units are implemented, the algorithm will start detecting the blocks and the interfaces of the 3D block structure that you have sketched. It will print in the command line the total number of blocks and the contact interfaces that it detected. FindItEasy3D will finish the job by creating the input file for the software that you need. The input files will be stored in the same folder where the algorithm is located. 

# Structure of the code
The code consists of the following steps:

1. __Extract the geometry from the Rhino model__
   1. Select all the "Box type" elements
   1. Assign an ID to each block 
   1. Extract the dimension, coordinates of the centre of mass and volume of each block 
 1. __Find the contact pairs among all blocks__   
    1. Define contact pairs for the block faces belonging to the xy-plane
    1. Define contact pairs for the block faces belonging to the yz-plane
    1. Define contact pairs for the block faces belonging to the xz-plane
  1. __Find the contact points__  
     1. Define and sort the contact points for each contact pair
     1. Define and sort the vertices of each interface
   1. __Generate the input file__  
      1. Create the input file for LiaBlock_3D 
      1. for 3DEC 
      1. and for OpenSees (coming soon)


# Use with LiaBlock3D
## Input file 
FinditEasy3D creates a txt-file named "LiAInputFile.txt" including all the information needed to generate the geometry of your 3D block structure into LiaBlock3D. LiaBlock3D requires nonetheless an excel file to run a simulation. This excel file can be created simply by copying and pasting the content of the txt-file into an excel spreadsheet.  Another step is required before running the excel file by Lia: through the "Find and Select" excel command, replace the "&" symbol with the "'" symbol. Doing so, it will be possible to build and run your model into LiaBlock3D. For further information about the use of the software please follow the [manual](https://github.com/eesd-epfl/FindItEasy3D/blob/master/LiaBlock3D/Manual/LiABlock_3D%20Getting%20started.pdf).
      
## Benchmarking of the algorithm
The algorithm allowed us to reproduced different structural examples already tested and published in the literature [1].

<p align="center"> <img
src="https://user-images.githubusercontent.com/51320592/60103480-f46d4580-975f-11e9-9a32-902b1406ecc8.jpg" width="750" /> 
<\p>
<p align="center">
<i> In-plane loaded masonry walls - Example 4 (left), Example 6 (right) </i>

<p align="center"> <img
src="https://user-images.githubusercontent.com/51320592/60175851-05c45980-9815-11e9-8362-4189a25a9c78.jpg" width="450" /> 
<\p>
<p align="center">
<i> Masonry wall with one side wall - Example S12 </i>

<p align="center"> <img
src="https://user-images.githubusercontent.com/51320592/60175941-3c9a6f80-9815-11e9-9ff7-2bcc2e77ba22.jpg" width="450" /> 
<\p>
<p align="center">
<i> Masonry wall with two side walls - Example S23 </i>

[[1] Limit analysis of 3D masonry block structures with non-associative frictional joints using cone programming](https://www.sciencedirect.com/science/article/pii/S0045794914001540)

# Use with 3DEC
FindItEasy3D gives you as output a txt-file containing all the code needed to re-create the geometry of the structure into the software 3DEC (Itasca). The file is named "3DECInputFile.txt" and is stored in the same folder than the algorithm. 

The algorithm allowed us to generate automatically the structure of this complex masonry building, composed by 1340 blocks and 9360 interfaces!        

<p align="center"> <img
src="https://user-images.githubusercontent.com/51320592/61956240-fc1d4580-afbc-11e9-8b9a-9244cbddc793.png" width="850" /> 
<\p>
<p align="center">
<i> Sketched Rhino structure </i>

<p align="center"> <img
src="https://user-images.githubusercontent.com/51320592/61935498-eee76300-af8a-11e9-8b6f-f9ce051deee9.png" width="850" /> 
<\p>
<p align="center">
<i> Generated 3DEC model </i>

##  Acknowledgements

We are grateful to Prof. [Francesco Portioli](https://www.docenti.unina.it/#!/professor/4652414e434553434f2050414f4c4f20414e544f4e494f504f5254494f4c49505254464e433732503137483739334c/riferimenti) (University of Naples Federico II) for his technical support in using LiABlock_3D and for providing us with examples of an input file allowing us to validate the script.