**All development practices you must have continuous integration . There are 5 stages**
*    Stage 0 - No CI tool
*    Stage 1 - CI tool nightly feedback on build , test
*    Stage 2 - CI tool with immediate feedback on build , test 
*    Stage 3 - CI tool with Immediate feedback on build , test , quality
*    Stage 4 - CI tool with immediate feedback on build , test  , quality and deploy to dev / staging env
*    Stage 5 - CI tool with immediate feebaach on build , test ,  quality and deploy to prod env


### Architecture
* Node - Custer of machine
* Master node - Master jenkins
* Slave node - Slave jenkins
* Master node delegates work to slave node
* Ecah node will executor jobs . No of jobs that can be run parllely on that machine

### Install

* Install Java
* Install war file
* Go to dashbord to see jobs , queue jobs , executors , 

 