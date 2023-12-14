# Overview
This page provide's an overview of Nicholas Buckley's contribution to the AESD Final Project

# Video Outline
See [FinalProjectQuickOverviewNB](https://drive.google.com/file/d/1gBtNbJtxqNtyKro5g7wsxzWL3jtLyvOe/view?usp=sharing)
(as of 12/13/2023 10:46pm it's still uploading)

This video demonstrates:
* How to setup the project
* Hardware Overview
* Printer control via webserver
* Overview of webserver 

## Challenges
The most difficult Challenges faced when implementing this project were:
* Understanding intricacies of yocto bitbake recipes
* Applying and adapting recipes from older distribution releases to the current Nanbield release
* Understanding and adapting to python version differences
* Integration of python packages
* Integration of open source applications, and the bugs that come with
* Systemd services vs systemv (units and targets vs. init scripts and run levels)

## Lessons Learned
The most important topics I learned from this project were:
* Gaining much more extensive knowledge and experience with the layers. recipes, and configuration files that make up yocto distributions
* Learning about the python package build process and how it can handle cross compiling, and sometimes how it can't
* Much of this knowledge for right now seems to have to come from experience, even tools only a year or so old can be incredibly out of date ( I'm looking at you pipeo ) so I need to sink my teeth further in and continuously keep getting more proficient!