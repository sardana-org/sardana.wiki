# Introduction

Used terminology:

* plugin - any of the Sardana plugin (controller, macro, recorder, widget, complete GUI)
* project - synonym to repository e.g. git, mercurial, etc. with eventual infrastructure like issue tracker, wiki, etc.
* python project - top level python package + `setup.py`, etc. 

[SEP16](https://github.com/reszelaz/sardana/blob/76e709580122f481aa17bb0457ea42f541fd5a68/doc/source/sep/SEP16.md) leaves to the plugin developer the decission on how to organize the project. However based on years of experience of developing Sardana plugins we have observed common patterns and questions that emerge to the developer on how to organize the project. This document does not give neither clear answers nor rules but analyzes the possible scenarios and share the lessons learnt.

# Question 1: Single project or multiple projects?

Let's analyze an example of the IcePAP motion controller. Currently we have developed one motor controller and one trigger/gate controller as well as a set of macros for the IcePAP motion controller. You could either organize this project(s) in the following way:
* one project for motor controller, another one for trigger/gate controller and one common for all the macros
* one project for controller type plugins (both motor and trigger/gate) and another one for macro type plugins
* only one project for all plugins related to IcePAP

We believe that having all related plugins in one project gives the following benefits
* reduces the overhead of project administration maintenance 
* facilitates the related plugins discovery - everything in one place

So we could recommend to organize in one single project all types of plugins related to each other by some characteristic. The characteristic examples could be:
* hardware/instrument type e.g. IcePAP motor controller, HKL
* specific system e.g. beamline, laboratory
* generic plugins for a control system e.g. Tango, EPICS, Lima
* generic plugins for a given type (and family) e.g. pseudo motors, recorders