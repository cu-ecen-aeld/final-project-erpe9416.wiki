# Overview
This page provides an overview of Eric's contribution to the Smart Alarm Clock and HUD AESD Final Project

# Video Outline
See https://www.youtube.com/watch?v=K7MBYetdGcA

The video demonstrates:

- The boot-time configuration of the necessary video, audio, and network drivers to execute the program
- The automatic NTP synchronization and launching of the Smartclock program
- The Smartclock HUD, which is automatically updated with the current date, time, and weather
- The functionality of the Smartclock GPIO pushbuttons, which can be used to input an alarm time
- The USB speaker, which will play an alarm when the alarm time is reached
- The custom housing designed to hold the Smartclock and peripherals

# Challenges
My most difficult challenge when implementing this project were:

- Getting the graphics drivers working. I spent a week and a half trying to get a GUI program running. I overcame many driver/configuration issues and tried a few different approaches--even switching from an Rpi4 to 3b+ to more closely follow an online guide--but eventually would run into an issue I couldn't quite figure out. Ultimately I found LVGL, which was easy to get running in Buildroot and create an appealing GUI with, largely thanks to its ability to be simulated on Windows.

- Integration. Network communication, GPIO polling, and USB audio only took me a few hours each to implement. Combining them into a single program with the GUI, however, was quite difficult. This is because an LVGL app is built with a CMake structure that is more complicated than the Makefiles used in our assignments. The hardest part for me was figuring out how to properly point CMake to libraries I had installed via Buildroot.

- Automatic building. Also due to the more complicated LVGL structure, I had a difficult time building my LVGL app inside a Buildroot package. I had to figure out how to build the app inside an .mk file with CMake and place the executable where my target could execute it.

# Lessons Learned
The most important topics I learned from this project were:

- How to use Buildroot. This project required me to develop a deeper understanding of how Buildroot works, and now I am confident that I could create my own project with it. 
- Working with drivers can be difficult. While debugging this project, I faced a lot of issues that were hard to track down and understand at my current skill level. Many issues had me stuck for so long that I worked backwards to try another approach. But others I was able to figure out and make some progress.
- Spend some time exploring the available options before focusing too hard on one of them. I didn't discover LVGL until I was over a week into trying to get my GUI running. I did learn a lot by troubleshooting my way down other paths, but this project would have been a lot less time-consuming if I had explored other options earlier. 