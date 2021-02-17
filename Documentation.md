
# Minecraft Datapack Generator (MDG)

## Introduction

MDG is a fast, simple and smart way to create a datapack, with this branch class based, you can use some class to create your datapack

## **WARNING**

This wiki is JUST for this branch, if you need the wiki for another branch select the branch in code page and return to the "wiki" category

## Class documentation

* Datapack
  * Description :

    This class is the first thing you sould do after importing the library in you python script, just do :
  * Usage :

    ```py
    from MDG import *
    datapack = Datapack('datapack name', 'datapack description', 'datapack version)
    ```

  * Methods :

    * add_workspace(workspace: Workspace) : Use this method when you added all your files in it, after when you will use the build method to build your datapack but if you don't use this method

    * build(path: str, functions: list, force=False) : this method allow you to build your datapack
