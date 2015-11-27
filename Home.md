This software finds suitable oligos ( primers ) needed to construct targeting vectors that are used to knock out specific Human or Mouse genes. This group of oligos is called a 'Design', these designs can be stored in either our [LIMS2](https://github.com/htgt/LIMS2-WebApp) or [WGE](https://github.com/htgt/WGE) systems.

The software is setup as a command line app, and can create a number of different design types.
There is also a web based GUI that uses this software at both [LIMS2 website](http://www.sanger.ac.uk/htgt/lims2) and [WGE website](http://www.sanger.ac.uk/htgt/wge/) websites.

There are a number of wiki articles available with details of different aspects of this software:
* [[Overview]] : Overview of the design creation process.
* [[Design-Create-Running-Instructions]] : How to run design creation jobs
* [[Design-Software-Notes]] : How the software has been designed
* [[Development]] : How to develop and deploy software
* [[Design-Attempts]] : Details on the design attempts table and interfaces
* [[Alignments]] : Notes on the global specificity checks we carry out on the oligos
* [[Design-Fail]] : Some ideas on how to work with failed design attempts.
* [[Gibson-Designs]] : Details of designs used for Gibson assembly.
* [[Short-Arm-Designs]] : Shortening the arms of current legacy designs.
* [[Primer3]] : How we use Primer3
* [[Possible-Future-Work]] : Ideas for future development work to improve software
* [[Fusion-Deletion]] : Details of the changes made for Fusion designs