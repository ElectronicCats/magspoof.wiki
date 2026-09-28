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

> [!Warning]
> MagSpoof is a wireless penetration testing tool intended solely for use in authorized security audits, where such usage is permitted by applicable laws and regulations. Before utilizing this tool, it is crucial to ensure compliance with all relevant legal requirements and obtain appropriate permissions from the relevant authorities.
>
> It is essential to note that the board does not provide any means or authorization to utilize credit cards or engage in any financial transactions that are not legally authorized. Electronic Cats holds no responsibility for any unauthorized use of the tool or any resulting damages.

## Features

MagSpoof by Electronic Cats is a device that can spoof/emulate any [magnetic stripe](https://en.wikipedia.org/wiki/Digital_card#:~:text=A%20magnetic%20stripe%20card%20is,past%20a%20magnetic%20reading%20head.) or credit card. It can work "wirelessly", even on **standard magstripe/credit card readers**, by generating a strong [electromagnetic field](https://en.wikipedia.org/wiki/Electromagnetic_field) that emulates a traditional magnetic stripe card.

MagSpoof comes with a preloaded firmware that includes a Serial CLI in which you can save and emulate [Track 1](https://en.wikipedia.org/wiki/Digital_card#Track_1) and/or [Track 2](https://en.wikipedia.org/wiki/Digital_card#Track_2) directly from the [RAM](https://en.wikipedia.org/wiki/Random-access_memory) or [EEPROM](https://en.wikipedia.org/wiki/EEPROM) memory.

You can use the tool **https://magspoof.rf-village-mx.com/** to start working with MagSpoof right away without needing to install any other software.

Additionally, MagSpoof comes with exposed [UART](https://es.wikipedia.org/wiki/Universal_Asynchronous_Receiver-Transmitter) pins to which you can connect an external magstripe reader; this way, MagSpoof can directly load the data received by the reader, making it an all-in-one tool.



## Technical Specifications

> [!Important]
> The microcontroller on this board runs at 3.3V, which means that you must never apply more than 3.3V to its Digital and Analog pins.

<table><thead>
  <tr>
    <th colspan="4">Board</th>
  </tr></thead>
<tbody>
  <tr>
    <td>Name</td>
    <td colspan="3">MagSpoof</td>
  </tr>
  <tr>
    <td colspan="4"><b>Microcontroller</b></td>
  </tr>
  <tr>
    <td colspan="4"><a href="https://www.wch-ic.com/downloads/CH552DS1_PDF.html">CH552G</td>
  </tr>
  <tr>
    <td colspan="4"><b>Coil driver</b></td>
  </tr>
  <tr>
    <td colspan="4"><a href="https://ww1.microchip.com/downloads/aemDocuments/documents/APID/ProductDocuments/DataSheets/21421E.pdf">TC4422</td>
  </tr>
  <tr>
    <td colspan="4"><b>USB connector</b></td>
  </tr>
  <tr>
    <td colspan="4">USB-C</td>
  </tr>
  <tr>
    <td colspan="4"><b>Communication</b></td>
  </tr>
  <tr>
    <td>UART</td>
    <td colspan="3">Yes</td>
  </tr>
  <tr>
    <td colspan="4"><b>Power</b></td>
  </tr>
  <tr>
    <td>I/O Voltage</td>
    <td colspan="3">3.3V</td>
  </tr>
  <tr>
    <td>Supported battery</td>
    <td colspan="3">Single Cell Li-Ion/LiPo</td>
  </tr>
  <tr>
    <td colspan="4"><b>Clock speed</b></td>
  </tr>
  <tr>
    <td>Main Processor</td>
    <td colspan="3">CH552 up to 24 MHz</td>
  </tr>
  <tr>
    <td colspan="4"><b><b>Memory</b></b></td>
  </tr>
  <tr>
    <td>CCH52</td>
    <td colspan="3">1KB xRAM, 256 iRAM</td>
  </tr>
 <tr>
    <td>EEPROM</td>
    <td colspan="3">16KB </td>
  </tr>
  <tr>
    <td colspan="4"><b>Dimensions</b></td>
  </tr>
  <tr>
    <td>Width</td>
    <td colspan="3">32.5 mm</td>
  </tr>
  <tr>
    <td>Length</td>
    <td colspan="3">76.5 mm</td>
  </tr>
</tbody></table>

## Downloadable resources

<table>
  <thead>
    <tr>
      <td style="padding-right: 20px;"><a href="https://github.com/ElectronicCats/magspoof/tree/CH55/V5/Hw"><b>CAD Files</b></a></td>
      <td><a href="https://github.com/ElectronicCats/magspoof/tree/CH55/V5/Case"><b>3D Case Files</b></a></td>
    </tr>
  </thead>
</table>
