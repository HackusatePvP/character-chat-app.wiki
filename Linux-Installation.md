This page is for assisting installations on Linux. Linux is a very robust operating system with many different distros which drastically change how it works. Do not use Linux unless you can handle frustration.

**IMPORTANT**: Ubuntu is the supported platform. Do not follow this guide with any other distro. Ubuntu distros like, Mint and Pop should work.

## Before You Start
The application will try to set file permissions automatically. This is not guaranteed to work and you might to need permissions using `chmod`. Ensure the jar file has permissions to launch.

## Starting
This guide will be specific to Debian using PopOS developed by system76. The installation should translate to both Ubuntu and Mint. An internet connection is required.

First download the latest ubuntu zip release. Extract this to a folder that has read and write permissions for the current user. Some files in the folder will need to have elevated permissions. Use the command `chmod +x {file}` to elevate permissions. The `character-chat-app.jar`, `llama-cli` and `llama-server` all need to be elevated with chmod. If you do not have llama files, please update the backend using the updater.

## Models

Once all files are elevated restart the application if it is opened. Next configure the llama.cpp settings in the `Models` page. Please ensure your graphics card is listed in the drop down box. If it is not, there is a permission issue. Repeat the first steps, ensuring you did all files.

Next download a model and place it inside the model path. You might have to restart the application for the model to appear. If the model does not appear after a restart elevate the model file. If you continue to have problems, you need to diagnose what is wrong.

Select your model in the drop down box. Increase your GPU Usage to maximize performance, while leaving headroom for the operating system. Linux doesn't need much. Reload the server.

## Server
If the server fails to start or reload there is an issue with permissions. Ensure both `llama-server` and `llama-cli` have read/write/execute for all groups and users. If the file has permissions, and the server won't start, its most likely a compatibility issue. For llamacpp linux, Ubuntu is the main supported operating system. If you are using another distro you may need to find or even compile llama.cpp files for your operating system.

## Linux Quirks
The application was made specifically for Windows. Some windows features do not transfer over to linux. Some call these critical issues, some call them quirks. Process management does not work with linux as of version 1.1.3. Ensure you do not have multiple instances of the application opened at once. The next issue is with drives. Linux has always had limited support for additional drives. JavaFX components do not read/locate other drives for linux.