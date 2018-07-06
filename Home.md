Generating New Surface VTK Files
The purpose of the guide is to help future interns generate new VTK files using MindBoggle and ROYGBIV. Because my knowledge is limited, this guide will be limited in its usefulness.

Getting Started
First, follow this guide and get as far as you can: http://mindboggle.readthedocs.io/en/latest/ 

Tips
1.	Docker: If you are using Docker, and a windows Environment greater then windows 7, I recommend getting docker from this link: https://docs.docker.com/docker-for-windows/install/#start-docker-for-windows. There are two different versions of Docker. Docker for windows 10 won’t allow you to use any virtual environment, due to Windows Hyper-V restrictions. However I would recommend using this version as opposed to the Docker toolkit. You will also need to make sure that you enable virtualization in the BIOS. 

2.	Understanding the example data: On the mindboggle webpage they provide example data for you to use. I haven’t the foggiest idea why there is an mri file (notice that it’s extension is nii.gz), and a set of files called mindboggle_input_example.zip. You will need both the mri data and mindboggle_input_example.zip. HOST should point to the folder containing mindboggle_input_example.zip (unzip it). IMAGE should point to the T1 Image file at example_mri_data/T1.nii.gz. 

3.	Use PowerShell to run MindBoggle:  I found using PowerShell to run mindboggle to be straight forward. I would recommend using these following commands in PowerShell: 
$DHOST=/Users/binarybottle  ( Path where you input/output data should be located. I.E. mindboggle_input_example file).
$DOCK=/home/jovyan/work  ( No idea why this extension is the way it is. This is the working directory in the docker container).
$IMAGE=$DOCK + /example_mri_data/T1.nii.gz  ( T1 mri image )
$ID=arno  (Notice that arno correlates with arno in the example data…)

4.	Run the image: Run the following command. Notice the {} around $DHOST and $DOCK. 
docker run --rm -ti -v ${DHOST}:${DOCK} --entrypoint /bin/bash nipy/mindboggle

5.	Inside of the docker container run the following commands, first to reset the variables (we are now in a Linux environment), then to set the output data destination, and then finally to start the data processing. It took my home PC several hours to process the data, and generate the surface files.
DOCK=/home/jovyan/work  # path to HOST from Docker container
IMAGE=$DOCK/example_mri_data/T1.nii.gz  # input image on HOST
ID=arno  # ID for brain image
	FREESURFER_OUT=$DOCK/freesurfer_subjects
	recon-all -all -i $IMAGE -s $ID -sd $FREESURFER_OUT

`foo`$DHOST=/Users/binarybottle
 $DOCK=/home/jovyan/work
 $IMAGE=$DOCK
 $ID=arno

 docker run --rm -ti -v ${DHOST}:${DOCK} --entrypoint /bin/bash nipy/mindboggle

 FREESURFER_OUT=$DOCK/freesurfer_subjects
 recon-all -all -i $IMAGE -s $ID -sd $FREESURFER_OUT`



6.	Now we will use get_data.py to generate VTK files. This file can be found in your roygbiv folder. For it to generate VTK files, you will have to run it in a python environment that has support for VTK. I recommend using conda (Anaconda) and following this guide: https://github.com/conda-forge/vtk-feedstock
7.	Use conda to run get_data.py found at roygbiv/roygbiv/get_data.py




