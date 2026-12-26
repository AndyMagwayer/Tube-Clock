# Tube Clock
<br>
а

## Deploy: https://js-border-radius-hw-2.netlify.app




##Tube Clock is a DIY project created by AndyMagwayer, which involves building a unique and stylish clock using Nixie tubes. The project is available on GitHub and aims to provide instructions and code for building your own Tube Clock.

## Project Description
The Tube Clock project combines a vintage aesthetic with modern technology to create a captivating time-keeping device. It utilizes Nixie tubes, which are gas-filled display tubes that were popular in the mid-20th century. These tubes feature numerical digits and emit a soft, warm glow when activated, providing a unique and visually appealing way to display the time.

## The project repository contains comprehensive documentation, including a detailed bill of materials, schematics, step-by-step assembly instructions, and source code. The code is written in Arduino, a popular open-source electronics platform, making it accessible and easy to modify for individual preferences or customization.

## In addition to the hardware and software resources, the repository also includes high-quality images of the finished Tube Clock, allowing you to get a clear vision of the end result. The provided documentation ensures that even those with limited electronics experience can follow along and successfully build their own Tube Clock.

## Features
The Tube Clock project offers the following features:

1. Nixie Tube Display: The clock utilizes Nixie tubes, which give it a vintage and retro look, reminiscent of an earlier era.
2. Adjustable Brightness: The brightness of the Nixie tubes can be adjusted to suit personal preference or the lighting conditions of the room.
3. RTC Module: The clock employs a Real-Time Clock (RTC) module, which accurately keeps track of time, even in the event of power loss.
4. Alarm Functionality: The Tube Clock features an alarm feature, allowing you to set an audible alarm to wake you up or remind you of important events.
5. NTP Time Synchronization: The clock can synchronize its time with a Network Time Protocol (NTP) server, ensuring accurate timekeeping.
<br>
<br>
How to Get Started
To get started with building your own Tube Clock, follow these steps:
<br>
<br>

1. Visit the Tube Clock GitHub repository.
2. <br>
3. Review the documentation, including the bill of materials and assembly instructions, to ensure you have all the necessary components.
4. <br>
5. Set up the Arduino development environment on your computer if you haven't already.
6. <br>
7. Download the source code from the repository.
8. <br>
9. Connect the necessary hardware components according to the provided schematics.
10. <br>
11. Upload the code to your Arduino board.
12. <br>
13. Power on the Tube Clock and enjoy!

<br>
<br>
<br>
Feel free to modify the code or customize the clock to suit your preferences.

## Contributions
The Tube Clock project welcomes contributions from the community. If you have any bug fixes, improvements, or new ideas, you can contribute by submitting a pull request on GitHub. Please make sure to follow the contribution guidelines outlined in the repository.

## License
Tube Clock is released under the MIT License. See the LICENSE file for more details.

Acknowledgments
The Tube Clock project would like to acknowledge and express gratitude to the following individuals and projects:

- AndyMagwayer: The creator of the Tube Clock project.

- Open-source community: For their continuous support and contributions.

- Arduino: For providing the powerful platform for developing the Tube Clock.

- Nixie tube enthusiasts: Whose passion and knowledge inspired this project.

# Conclusion
The Tube Clock project offers a unique DIY experience for individuals interested in building their own Nixie tube clock. With comprehensive documentation, easy-to-follow instructions, and a passionate community, it provides an opportunity to create a visually stunning and functional timepiece.

If you appreciate vintage aesthetics and the captivating glow of Nixie tubes, the Tube Clock project is a must-try. Start building your own Tube Clock today and add a touch of nostalgia to your living space!

## Check the final font in the cascade

The body in [main.css](main.css) lists five separate `font-family` declarations in sequence, not one fallback stack. `Digitalism` is the last declaration and therefore wins, with `sans-serif` as its fallback; earlier LCD names do not automatically take over if that font is unavailable. For a reliable digit appearance, use one ordered fallback list and compare the display with the imported stylesheet blocked.
