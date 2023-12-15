# Installing Arduino IDE

## Download Arduino IDE
The Arduino Integrated Development Environment - or Arduino Software (IDE) - contains a text editor for writing code, a message area, a text console, a toolbar with buttons for common functions, and a series of menus. The Arduino Software allows you to write programs and upload them to your board.

First, you will need to download and install the Arduino IDE, which you can find [here](https://www.arduino.cc/en/software) available on different OS.
If needed, specific instructions are mentioned [here](https://www.arduino.cc/en/Guide).

If the installation was successful you should see the next window.

<a>
 <p align="center">
  <img src="https://user-images.githubusercontent.com/107638696/216461501-4e53cdaa-5579-4f11-9d7f-d41db0e1a244.png" height="500" />
 </p>
</a>

After installing Arduino IDE, in order to start programming with it, you'll need to install our boards core, 
don't worry it is nothing to write home about, here is a quick guide on how to install them.

# Installing Electronic Cats Boards core

You must install the SAMD board core of Arduino (versions 1.6.11 o later). 

In the menu bar select **Tools > Boards > Board Manager**

<a>
 <p align="center">
  <img src="https://raw.githubusercontent.com/wiki/ElectronicCats/HunterCatNFC/assets/foto1.jpg" height="500" />
 </p>
</a>

In the search bar write "SAMD", click on the **Arduino SAMD Boards 32-bits ARM Cortex M0+**, and then, click on the install button.

<a>
 <p align="center">
  <img src="https://raw.githubusercontent.com/wiki/ElectronicCats/HunterCatNFC/assets/foto2.jpg" height="500" />
 </p>
</a>

**Install "Electronic Cats" support**

To add board support for our products, open the Preferences window (**File > Preferences**). 

<a>
 <p align="center">
  <img src="https://raw.githubusercontent.com/wiki/ElectronicCats/HunterCatNFC/assets/foto3.jpg" height="500" />
 </p>
</a>

Now, copy and paste the following URL into the 'Additional Boards Manager URLs' input field:

	https://electroniccats.github.io/Arduino_Boards_Index/package_electroniccats_index.json

<a>
 <p align="center">
  <img src="https://raw.githubusercontent.com/wiki/ElectronicCats/HunterCatNFC/assets/foto4.jpg" height="500" />
 </p>
</a>

- If there is already an URL from another manufacturer in that field, click the button at the right end of the field. This will open an editing window allowing you to paste the above URL onto a new line.
- Press the "OK" button.
- Open the "Boards Manager" that is in Tools > Board > Board Manager.
- Then, write `Electronic Cats` in the search bar.
- Click install, just wait to finish installing, and close the window. 

<a>
 <p align="center">
  <img src="https://raw.githubusercontent.com/wiki/ElectronicCats/HunterCatNFC/assets/foto5.jpg" height="500" />
 </p>
</a>

- In **Tools > Boards**, scroll down the boards' list until you see the Electronic Cat's boards.

<a>
 <p align="center">
  <img src="https://raw.githubusercontent.com/wiki/ElectronicCats/HunterCatNFC/assets/foto6.jpg" height="500" />
 </p>
</a>

**IMPORTANT NOTE:** These board files have been updated for compatibility with Arduino version 1.8 and higher. Some boards (e.g. SAMD) may not compile correctly with earlier versions of Arduino. If you need compatibility with earlier versions of Arduino, you can choose previous releases of these boards from the Boards Manager.

# Bootloader Mode

MagSpoof V3 has a Bootloader Mode that is activated with a double-tap on the reset -RST- button. This Bootloader Mode performs a changing of the port that is currently recognizing the board on your computer. 

<p align="center">
  <img src="https://user-images.githubusercontent.com/122187221/227063964-297c8581-f7c6-48c9-8826-283f03a5dbf5.jpg" height="500" />
 </p>

Port recognizing the board, before activating the Bootloader Mode.

<p align="center">
  <img src="https://user-images.githubusercontent.com/122187221/233132793-7cb890a4-36b1-47e4-8f6d-2da9c3657f8a.png" height="500" />
 </p>

The Port changed after activating the Bootloader Mode.

<p align="center">
  <img src="https://user-images.githubusercontent.com/122187221/233132901-50d6170b-d91d-4402-a6b0-3fafdf42d10c.png" height="500" />
 </p>
