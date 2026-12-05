# Projekt fuer AAI Performante Bildsynthese WS2026/27 - Team Vesuv
Paul Graf / Julian Müller / Tom Nir

## Build information

This project uses the meson build system.  
The meson build system is available in most package managers, their website, and on GitHub:  
https://github.com/mesonbuild/meson  
https://mesonbuild.com/index.html

> [!NOTE]
> **Installing via apt (Debian, Ubuntu, etc.)**  
> ``sudo apt install meson ninja-build``
> 
> **Installing via dnf (Fedora, Centos, Red Hat Enterprise Linux, etc.)**  
> ``sudo dnf install meson ninja-build``
> 
> **Installing via pacman (Arch)**  
> ``sudo pacman -S meson``

## Building the project

First set up the meson build directory by navigating to project root directory in terminal emulator of your choice and running the command
``meson setup builddir``

To build the project run command  
``meson compile -C builddir``  

## Structure

main() creates a VulkanApplication object and calls vulkanApp.run(). Loading and main loop are done in the run() function.

## Description

tba

## Third party resources
todo: format nicely, put links, add objects and textures
- glm
- glfw
- stb_image.h
- 
