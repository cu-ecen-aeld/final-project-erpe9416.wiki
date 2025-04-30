By Eric Percin, 4/30/2025

# Overview
[LVGL (Light and Versatile Graphics Library)](https://docs.lvgl.io/master/index.html) is an easy-to-use graphics library that works well on a Raspberry Pi with Buildroot. It directly interfaces with the framebuffer driver, circumventing the need for X11 or a similar graphical interface. 

# Installation
If you're using a Raspberry Pi 4, you can follow [this guide](https://docs.lvgl.io/master/details/integration/os/buildroot/index.html) to create a demo LVGL app and Buildroot project.

# Customization
Now, you will have an LVGL app that is built using CMake and copied into your rootfs overlay. Using demo_app.c as a reference, create your own application and launch it from main.c.

# Simulation
LVGL provides a simulator you can use to design your GUI application. [This page](https://docs.lvgl.io/master/details/integration/ide/pc-simulator.html) has several sets of instructions for how to set the simulator up on specific OSs and IDEs. I tried a couple different approaches and found [Visual Studio 2019 on Windows](https://github.com/lvgl/lv_port_pc_visual_studio) to be the easiest to get working.

# Example Project
I used LVGL with an RPi 4 to create the Smartclock project shown below. For reference, you can find my [Buildroot configuration here](https://github.com/cu-ecen-aeld/final-project-erpe9416?tab=readme-ov-file), and my [custom LVGL application here](https://github.com/erpe9416/final-project-assignment-erpe9416). 

![image](https://github.com/user-attachments/assets/9f1cb884-4933-4562-b953-4daea8be4b56)
