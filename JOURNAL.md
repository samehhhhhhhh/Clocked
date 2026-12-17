---
title: "Clocked"
github: "https://github.com/samehhhhhhhh/Clocked"
description: "This project consists in making a simple alarm clock that rings at a configurable specified time. The time it shows can also be set/updated. It should work with rechargeable batteries and with an Arduino"
created_at: "2026-12-14"
total_time: "8h 30m"
---

# December 14, 2026: Beginnings !
<!-- fabricate:entry 6304 -->

I finally started my first fabricate project :)

So, what i did for today is write the readme.
In it, i gave an explanation on how does the clock work,
why i even began this project
and how i want it to look like

Here is a screenshot of the actual repo : 

![](https://fabricate.hackclub-assets.com/6a03317d167671197d38ad6f532d8d7cc6b97fc9333a26230711993741a15087/image-png/image.png)

**Total time spent: 30m**

# December 15, 2026: Choosing the components and learning.
<!-- fabricate:entry 6444 -->

### The learning

i spent some time learning how to use KiCad, Freecad and how to read datasheets. 

I watched these videos which were pretty ressourceful
- https://www.youtube.com/watch?v=vLnu21fS22s&t=322s
- https://www.youtube.com/watch?v=d9_-lQq8ShE
- https://www.youtube.com/watch?v=3FGNw28xBr0
- https://www.youtube.com/watch?v=E14m5hf6Pvo&t=1364s

### The research for components 

i decided to stick with a TFT LCD display the ILI9486, 
like this LCD TFT Tactile 3.5″ its
really versatile and especially, it lets me draw stuff with colors :>

I'll need 4 push buttons, wires (duh), resistors for the TFT IPS display,

For battery, i can use a li-ion battery 

for a microcontroller, i will use an arduino. 

### Schematics begginings

I created the KiCad project and got started on the schematic by adding an arduino nano and 4 buttons connected to it. 

![](https://fabricate.hackclub-assets.com/8ddf1b36d8aa0857766abdcced347e26d9c61bd7298c43ee62516ade4fbc5845/image-png/image.png)

**Total time spent: 2h**

# December 16, 2026: Making progress on the schematics
<!-- fabricate:entry 6507 -->

Today i made progress on the schematics, 

### The LCD display symbol

I finally figured out that the datasheet i was using wasn't for the LCD display arduino module
but rather for the actual LCD display (I was starting to wonder why does it have 30 pins) So i finally was able to have a reference for the symbol and started making it,
this video really helped : https://www.youtube.com/watch?v=w8UJU_1F6zo

![](https://fabricate.hackclub-assets.com/2bc54ca1488396309919b47f16041fb486d89847a10a3762d3817c191a2d702b/image-png/image.png)

![](https://fabricate.hackclub-assets.com/1f6e81c2530849390e434dff11ecb89d84ca7b9b91eaab26249ec07adc35147e/image-png/image.png)

![](https://fabricate.hackclub-assets.com/dda4c68d9f7c2248c16ab405a9538b10cb5877f6e7717e6f18f1fbda2ed92834/image-png/image.png)

Then, it was time to add it to the schematic and link it to the arduino

### Progress on the schematic

I added the custom symbol i made for the LCD display and started wiring it to the arduino nano

This is how it ends up looking like : 

![](https://fabricate.hackclub-assets.com/b4290d0a48715eff61baa20300f5f25120911cbd135338bca8a79d31f94534fe/image-png/image.png)

I'm going to try getting feedback for it.

**Total time spent: 3h 30m**

# December 17, 2026: Working towards the PCB
<!-- fabricate:entry 6703 -->

Time to work on making the actual PCB ! 

### My idea 

The main PCB will be on the back of the clock, right on top of the batteries and the charging port. It will hold the arduino, and the three back buttons. 

The connection between the pcb and the LCD display will be done thanks to male pins,

### Making the LCD display footprint on the PCB

After watching hours of content this is what i came up with 

![](https://fabricate.hackclub-assets.com/3783df7a922eadd7ce4ca814139f41d2890d9dfcbbdd27acb2516416bcc95abc/image-png/image.png)

After fixing the pin size issues

![](https://fabricate.hackclub-assets.com/16314de13a14b90c85e909a8ce579e0fc6e8f99177849a3913c7131cffa52c3d/image-png/image.png)

![](https://fabricate.hackclub-assets.com/f6421c4b6cec703f5dedc59d42d3d156aad4aa9ea5d969a725c7583d63149b7b/image-png/image.png)

### Starting to make the PCB 

Another new tool today, the PCB editor, i had to watch a video to understand how it works,

the thing is that when i reached the step of adding my components from the schematics, and got this... 

![](https://fabricate.hackclub-assets.com/77030e8d1d6e9b7094e4018ae8c075e702b17f4c1e08de3358861092f5e1ce4c/image-png/image.png)

I knew that i had alot to fix

**Total time spent: 2h 30m**
