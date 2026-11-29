---
layout: home
title: FPGA VGA Driver Project
tags: fpga vga verilog
categories: demo
---

The aim of this project was use Verilog and a Basys 3 Development board to generate graphics ona a VGA monitor. I started with the ColoursStripes template code. I made changes with the code and I learned how it works. After that I added a French, Italian, German and Jamaican flags. I added a 2 switches to change between them. This project helped me understand how vga graphics and pixel coordinates work.

## **Template VGA Design**

I started this project with the original VGA template which displays eight vertical colour stripes on the monitor. Before making my own design, I tested the template on the Basys 3 board and tried to understand how the pixel coordinates, RGB values and VGA signals work together. This helped me understand which parts of the code I needed to change to display my own graphics.

<img width="4000" height="3000" alt="20261125_142358" src="https://github.com/user-attachments/assets/35d97a94-4aa9-4a50-9bb7-3f92744fc853" />

### **Project Set-Up**

I used Vivado to develop the code for my Basys 3 board. My project uses row and column coordinates to determine the position of each pixel on the VGA monitor. The RGB outputs control the colour of each pixel. I used SW0 as the reset switch and SW1 and SW2 to change between the flags.

<img width="1204" height="600" alt="Screenshot 2026-11-25 164102" src="https://github.com/user-attachments/assets/14726340-9afe-4b15-9340-3d40e10628f0" />

### **Template Code**

The original ColourStripes template displays eight vertical colour stripes on a VGA monitor. It uses column coordinates and RGB values to control the colour of each pixel. The VGASync module generates the synchronisation signals to display the pixels in the correct position on the screen.

### **Simulation**

I used the provided testbench in Vivado to simulate the original VGA design. The testbench generates the clock and reset signals and allows me to check the RGB outputs, pixel coordinates and VGA synchronisation signals. Some signals showed undefined values during the simulation.

<img width="1062" height="680" alt="image" src="https://github.com/user-attachments/assets/aa735dfe-38dd-4a0a-ad9a-cc22ad02e4ea" />

### **Synthesis**

After I finished my new design, I ran synthesis and implementation again. My new design has more logic because I added two switches and different conditions for each flag. I also checked the schematic to understand how my new code works inside the FPGA.

After that I generated the bitstream and uploaded it to my Basys 3 board to test my new design.

### **Demonstration**

I tested the original template on my Basys 3 board. All eight colour stripes were displayed correctly on the VGA monitor.

## **My VGA Design Edit**

For my own design, I decided to create four different country flags which are French, German, Italian and Jamaican flags. I wanted to use two switches to change between these flags without programming the board again.

The first three flags were easier to create because they have horizontal or vertical stripes. The Jamaican flag was more difficult because it has diagonal lines. I needed to do some calculations with row and column coordinates to create these lines.

### **Code Adaptation**

#### **Switch Selection**

I added a two-bit switch input to the ColourStripes module. I used a case statement to select between the four flags. Two switches give me four different combinations, so I can change the flag without programming the board again.

#### **French, German and Italian Flags**

I used column coordinates to create the vertical stripes for the French and Italian flags. For the German flag, I used row coordinates because it has horizontal stripes. I divided the screen into three parts and changed the RGB values for each part.

<img width="431" height="461" alt="Screenshot 2026-11-25 161320" src="https://github.com/user-attachments/assets/ce94bc0a-d456-4459-a90e-9b35e68b18ab" />

<img width="330" height="344" alt="Screenshot 2026-11-25 161327" src="https://github.com/user-attachments/assets/9cd7b3cd-9e72-4c42-b742-77f1968ad538" />

<img width="342" height="361" alt="Screenshot 2026-11-25 161331" src="https://github.com/user-attachments/assets/2f631e8e-b6ca-41a7-8b82-a5d58188f77e" />

#### **Jamaican Flag**

The Jamaican flag was the most difficult part of my design because of the diagonal lines. I multiplied the column coordinates by 3 and the row coordinates by 4 to calculate the diagonal lines correctly. I used the BAND value to control the thickness of the yellow cross. After that I used if and else statements to display the yellow, green and black areas.

<img width="477" height="432" alt="Screenshot 2026-11-25 161342" src="https://github.com/user-attachments/assets/60a06738-c9ea-40e4-b88d-c1059e6364c2" />

<img width="371" height="232" alt="Screenshot 2026-11-25 161347" src="https://github.com/user-attachments/assets/8fc7416a-7d10-40b5-948e-fd786f8331f2" />

#### **RGB Register**

I used registers to update the RGB values on every rising edge of the clock. When the reset switch is activated, all RGB values become zero and the screen becomes black.
<img width="375" height="346" alt="Screenshot 2026-11-25 161351" src="https://github.com/user-attachments/assets/2dcecf0a-a315-4410-8596-36d26e9c60ec" />


### **Simulation**

I used Vivado to simulate my new design. I checked how the RGB values and pixel coordinates work with my new code. After that I tested my design on the Basys 3 board. I changed the switches and all four flags worked correctly.

### **Synthesis**

After I made changes to my code, I ran synthesis and implementation again in Vivado. My new design needs more logic than the original design because I added different conditions for each flag and calculations for the Jamaican flag.

Synthesis and implementation were completed successfully. After that I generated the bitstream and programmed my Basys 3 board.

### **Demonstration**

I tested my new design on the VGA monitor. I was able to change between all four flags by using SW1 and SW2. As you can see in the pictures below, all four flags worked correctly.

<img width="5712" height="4284" alt="Image (1)" src="https://github.com/user-attachments/assets/f8308eed-fe9c-439f-97e8-da34a8cfa394" />

<img width="5712" height="4284" alt="Image (2)" src="https://github.com/user-attachments/assets/17e95e6b-3806-4ee6-8ce7-ae4c2181c70a" />

<img width="4032" height="3024" alt="Image (4)" src="https://github.com/user-attachments/assets/357c636e-1b5e-4178-8615-d0c9132791ee" />

<img width="5712" height="4284" alt="Image (3)" src="https://github.com/user-attachments/assets/2c67675e-6938-49d8-92e5-e9fd76e4686f" />
