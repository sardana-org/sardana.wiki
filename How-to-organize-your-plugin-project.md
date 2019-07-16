# Introduction

Used terminology:

* plugin - any of the Sardana plugin (controller, macro, recorder, widget, complete GUI)
* project - synonym to repository e.g. git, mercurial, etc. with eventual infrastructure like issue tracker, wiki, etc.
* python project - top level python package + `setup.py`, etc. 

[SEP16](https://github.com/reszelaz/sardana/blob/76e709580122f481aa17bb0457ea42f541fd5a68/doc/source/sep/SEP16.md) leaves to the plugin developer the decission on how to organize the project. However based on years of experience of developing Sardana plugins we have observed common patterns and questions that emerge to the developer on how to organize the project. This document does not give neither clear answers nor rules but analyzes the possible scenarios and share the lessons learnt.

...