# MagSpoof
<p align="center">
  <a href="https://github.com/ElectronicCats/magspoof/wiki">
    <img src="https://github.com/user-attachments/assets/3f160b5a-c053-4b29-aa77-39914cad6678" width=85% />
  </a>
  <a href="https://github.com/ElectronicCats/magspoof/wiki">
    <img src="https://github.com/user-attachments/assets/2b5952f8-ed05-4a6b-9449-90f97c2e7ac9" width=85% />
  </a>
  <a href="https://electroniccats.com/store/magspoof-v4/">
   <img src="https://github.com/ElectronicCats/magspoof/assets/122187221/7bce4ed9-b3fa-47b6-a409-e554597693c4" width=35% />
  </a>
</p>

## Features

MagSpoof by Electronic Cats is a device that can spoof/emulate any [magnetic stripe](https://en.wikipedia.org/wiki/Digital_card#:~:text=A%20magnetic%20stripe%20card%20is,past%20a%20magnetic%20reading%20head.) or credit card. It can work "wirelessly", even on **standard magstripe/credit card readers**, by generating a strong [electromagnetic field](https://en.wikipedia.org/wiki/Electromagnetic_field) that emulates a traditional magnetic stripe card.

MagSpoof comes with a preloaded firmware that includes a Serial CLI in which you can save and emulate [Track 1](https://en.wikipedia.org/wiki/Digital_card#Track_1) and/or [Track 2](https://en.wikipedia.org/wiki/Digital_card#Track_2) directly from the [RAM](https://en.wikipedia.org/wiki/Random-access_memory) or [EEPROM](https://en.wikipedia.org/wiki/EEPROM) memory.

You can use the tool **https://magspoof.wardriving.lat/** to start working with MagSpoof right away without needing to install any other software.

Additionally, MagSpoof comes with exposed [UART](https://es.wikipedia.org/wiki/Universal_Asynchronous_Receiver-Transmitter) pins to which you can connect an external magstripe reader; this way, MagSpoof can directly load the data received by the reader, making it an all-in-one tool.

## Technical Specifications

> [!Important]
> The microcontroller on this board runs at 3.3V, which means that you must never apply more than 3.3V to its Digital and Analog pins.

