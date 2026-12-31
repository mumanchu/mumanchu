# _mumanchu_
Real name "Matt", _mumanchu_ comes from my original website name, https://muman.ch.

This depository contains a growing number of ~~good~~ reasonable quality (see [Disclaimer](./DISCLAIMER.md)) C++ classes and libraries based on the simple Arduino-style programming model. Almost all microcontrollers now have Arduino support packages. Most of the code in this repository is designed to be easily adapted to any architecture.

The Arduino programming model uses just two top-level functions, `setup()` and `loop()`. 

`setup()` runs after a power up or reset, and configures the hardware and software by calling the `begin()` methods of all the objects. 

`loop()` is called repeatedly to poll the objects for events and initiate the required actions. Methods called from `loop()` should not block or delay for more than a few milliseconds. Many features, such as communications, timing and PWM, use interrupt handlers in the background, so you don't need to worry about them. With this very simple design you can implement almost all small microcontroller projects.

For development, Microsoft Visual Studio 2026 Community Edition is used, with the Visual Micro extension, https://www.visualmicro.com. This combination provides excellent source code editing features, with full debugging if you have SWD, JTAG, ST-LINK, Atmel-ICE, etc.

I attempt to make the code as small and easy to understand as possible. With meaningful comments and readable code, giving these libraries some advantages.

Some of the libraries are for obsolete devices, but it's a shame to throw away the old code. Maybe someone can use it. 

**Go to the 'Repositories' tab to see all the libraries. Don't forget the `Next >` button at the bottom of the page!** \
https://github.com/mumanchu?tab=repositories

**Many of these libraries are available via the Arduino IDE's Library Manager** \
To find them, enter 'mumanchu' into the Arduino IDE's Library Manager search field.

More "interesting" things can be found in the blog...\
https://muman.ch/muman/index.htm?muman-matts-blog.htm

<br/>

> [!NOTE]
> All _mumanchu_ source code uses tabs, and tabs should be set to 4 spaces. If not, the source code may not look very pretty.


<!--
**mumanch/mumanch** is a ✨ _special_ ✨ repository because its `README.md` (this file) appears on your GitHub profile.

Here are some ideas to get you started:

- 🔭 I’m currently working on ...
- 🌱 I’m currently learning ...
- 👯 I’m looking to collaborate on ...
- 🤔 I’m looking for help with ...
- 💬 Ask me about ...
- 📫 How to reach me: ...
- 😄 Pronouns: ...
- ⚡ Fun fact: ...
-->
