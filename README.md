Author : Nazmul Rahad 
id: 024231005101183
instructor: Yamina islam

# OpenGL Setup for Code::Blocks

Follow these steps to set up **OpenGL with FreeGLUT** in Code::Blocks.

## 1. Download Required Files

* Download the FreeGLUT zip: [Download Link](https://drive.google.com/file/d/1crtUGKtRzHBhXSmHjO9_EzPy7xhvsZ-I/view?usp=drive_link)
* Install **Notepad++**: [Download Notepad++](https://notepad-plus-plus.org/downloads/v8.8.8/)

## 2. Copy Include Files

1. Open the FreeGLUT folder → `include/GL`
2. Copy **4 files** from here.
3. Paste them in:

   ```
   C:\Program Files\CodeBlocks\MinGW\x64\include\GL
   ```

## 3. Copy Library Files

1. Open FreeGLUT → `lib` → copy **2 files**
2. Paste them in:

   ```
   C:\Program Files\CodeBlocks\MinGW\x64\lib
   ```
3. Open FreeGLUT → `lib\x64` → copy **2 files**
4. Paste them in the same folder above.

## 4. Copy Binary File

1. Open FreeGLUT → `bin\x64` → copy **1 file**
2. Paste it in:

   ```
   C:\Windows
   ```

## 5. Update Code::Blocks Templates

1. Go to:

   ```
   C:\Program Files\CodeBlocks\share\CodeBlocks\templates\glut.cbp
   ```
2. Right-click → Open with **Notepad++** or **VS Code**
3. Find all instances of `glut32` and replace with `freeglut`
4. Save the file.

## 6. Update Wizard Script

1. Go to:

   ```
   C:\Program Files\CodeBlocks\share\CodeBlocks\templates\wizard\glut
   ```
2. Open the script with **Notepad++** or **VS Code**
3. Find all instances of `glut32` and replace with `freeglut`
4. Save the file.

✅ Now your Code::Blocks is ready to use **OpenGL with FreeGLUT**!
now open codeblock go to create the project with glut now do the rest 
