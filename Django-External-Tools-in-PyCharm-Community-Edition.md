# Introduction
[PyCharm](https://www.jetbrains.com/pycharm/download/) has a facility to integrate external tools and commands from within the IDE. This provides an opportunity to create to help with [Django development](https://docs.djangoproject.com/en/2.0/intro/tutorial01/). Note that these instructions are Linux-centric. However, you should be able to easily adapt to other environments.

# Creating a New Tool
To create a new tool, select File > Settings > Tools > External Tools from the PyCharm menu.

# Django External Tools
Here are the external tools that I've defined in Pycharm Community Edition.

##  Start a New Project
This tool initializes the current opened project with the Django pre-requisite files and folders. It executes the **_django-admin startproject_** command.

> Name: Start Django Project  
> Description: Initialize a new Django project  
> Program: /usr/local/bin/django-admin  
> Arguments: startproject $ProjectName$ $ProjectFileDir$  
> Working Directory: $ProjectFileDir$  