# Nucleosynthesis workshop @ CMU

Welcome to the wiki for the short workshop on nuclear astrophysics codes for nucleosynthesis calculations!




The workshop date is Friday 02/07/2020, starting at 9 am. Schedule and other details will be added soon.


## **Purpose of this wiki**

The wiki is meant as a way to post pieces of code, and perhaps more importantly, to communicate results from calculations, e.g., plots, movies, flow diagrams, etc.

### **Before you start**
**Things you will need for the workshop. Try this before you come to the workshop on Friday!** 

* You need to install **docker** in order to run the software code.
You can find docker from https://www.docker.com/get-started, you will need to sign-up and then download and install it by following the instructions. 

Alternatively, you can also use the link at runnable: [https://runnable.com/docker/getting-started/](https://runnable.com/docker/getting-started/) and follow the instructions there for your operating system. 


**NOTE:** If you are running a non-LTS version of UBUNTU (i.e. a .10 version instead of a XX.04, were XX is an even number, you will need to follow the instructions on [this link](https://goruncode.com/installing-docker-on-ubuntu-19-10-eoan-ermine/)


* Once docker is installed, follow the instructions at [https://github.com/mbradle/docker_single_zone](https://github.com/mbradle/docker_single_zone) to **run a simple calculation**

**NOTE for some linux Ubuntu users:**

The `docker`commands might need to be changed to `sudo docker`. 

For example: 

`docker build -t single_zone .`

might need to be changed to

`sudo docker build -t single_zone .`

***

One of the things you will be instructed to do at the link above is to download the data appropriate for webnucleo calculations. Some more detailed instructions about how to manipulate the downloaded data are included in the following link
[https://hub.docker.com/r/webnucleo/data_download](https://hub.docker.com/r/webnucleo/data_download). (If you are a beginner **you don't need to worry about this link right away**. Following the instructions of the bullet above will suffice. I just include this here for reference).


***



* Once you run the code you can check the output,t in PWD/work/output. The output can be analyzed with the wnutils routines: [http://wnutils.readthedocs.io](http://wnutils.readthedocs.io). Have Wnutils installed in your local machine as well. This website have the instruction tutorials on how to install wnutils.


**Post any questions or issues in the [discussion board here](https://github.com/orgs/Cmich-Nucleosynthesis-Workshop/teams/students)**
