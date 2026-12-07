# C02 Watch

A compact air quality monitor which tells me when to open the window, it measures C02 lvls with a SCD40 and shows the status on a oled display 

## Why does it exist

- Compact build: I wanted to build something really small all my other Projects were always so chunky
- Sensors: Building with more and more sensors and understanding more about them. With all my projects with sensors i now understand some of the electrical componets in my household.
- 3D Printer: High C02 Lvls can make you unfocused yet you cant see it so i made something where i know when to ventilate. Its very usefull if you have an 3D printer near you.

## Features

- WiFi value sending: Sends a message if you should ventilate. (Only sends when you need to ventilate)
- Compactness: Its overall really small and could fit in your pocket
- Oled Display: A Small Oled display, displaying the Humidity, Temperature and C02.
- Is able to read C02, Humidity and Temperature  

## C02 Lvls

| C02 ppm | Status |
|:---|:---|
| < 800 | Feeling Fresh? (Good) |
| < 1000 | All Good |
| < 1400 | Ventilate! |
| < 2000 | OPEN THE WINDOW! |

## BOM

|Item|Quantity|Total Price|Link|
| - | - | - | - |
|SCD40|1|18\.31 $|https://de.aliexpress.com/item/1005009897956849.html|
|0\.96 Display|1|2\.58 $|https://de.aliexpress.com/item/32233342471.html|
|ESP32 C3 Supermini|1|3\.20 $|https://de.aliexpress.com/item/1005007479144456.html|
|PCB|1|11\.43 $|ttps://jlcpcb.com/|
|Total||35\.52 $||

## Tools

- KiCAD (PCB / Schematic)
- Onshape (Case)
- Arduino IDE (Firmware / Code)

## Schematic

<img width="504" height="385" alt="Screenshot 2026-12-07 163116" src="https://github.com/user-attachments/assets/1debd5dc-9b53-4fd1-a1f5-45b92d931b58" />

## PCB

<img width="374" height="621" alt="Screenshot 2026-12-07 163814" src="https://github.com/user-attachments/assets/b6f0a4cb-ac60-4638-b68e-01dc34809ee5" />
<img width="434" height="495" alt="Screenshot 2026-12-07 163823" src="https://github.com/user-attachments/assets/032fc1e6-b158-4110-bf51-052f7e95ee97" />
<img width="582" height="640" alt="Screenshot 2026-12-07 163831" src="https://github.com/user-attachments/assets/3937cae3-0165-42f0-9290-eaffce87e588" />

## Case

https://cad.onshape.com/documents/07b841c45d9f1bf08a7e776d/w/510ad6007644d7df82c72374/e/ffcb9bb85cf861b1b03cc073

<img width="405" height="572" alt="Screenshot 2026-11-29 173931" src="https://github.com/user-attachments/assets/f4540dae-83be-4624-bc9f-8e783230b6ea" />

<img width="461" height="385" alt="Screenshot 2026-11-29 173956" src="https://github.com/user-attachments/assets/d6018f62-0353-4be6-b171-9cb39b7a79e3" />

<img width="512" height="486" alt="image" src="https://github.com/user-attachments/assets/36834bfb-56fe-48ab-8ca9-2800a11ad4fa" />

## Firmware

<img width="765" height="475" alt="image" src="https://github.com/user-attachments/assets/6bfca60b-65ae-4586-9173-7b81f28505d4" />

## Extras

Credits
- OmoCat (Silkscreen on my PCB not in the files!)

## Bonus

Idea Scatch

<img width="1152" height="625" alt="Unbenannt" src="https://github.com/user-attachments/assets/8f17b521-efa6-4fb4-a936-b02eab748329" />

