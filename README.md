# Velux for Apple Home

Open and close Velux windows and blinds with Siri and the Apple Home app, using a LilyGo T-Relay ESP32 board wired into the standard Velux wall switches. No Velux hub, and nothing changes on the window itself.

## How it works

Each relay on the board is wired across one button on a Velux wall switch: the KLI 311 for the window and the KLI 312 for the blind. When you ask Home to open or close something, the board closes the right relay for half a second, and the switch sees it as a button press.

The board runs [HomeSpan](https://github.com/HomeSpan/HomeSpan), so it shows up in Home as a bridge with two accessories: the window and the blind. Each one is either fully open or fully closed.

## What you need

- LilyGo TTGO T-Relay ESP32, 4 relays: two for the window and two for the blind
- LilyGo T-U2T USB to serial adapter, to program the board
- Velux KLI 311 wall switch, for the window
- Velux KLI 312 wall switch, for the blind
- A 24V DC power supply
- A soldering iron and some wire

## Set it up

1. Open the Arduino IDE, choose the ESP32 Dev Module board, and connect through the serial adapter
2. Upload the code
3. Set up Wi-Fi from the serial monitor
4. Add it to Apple Home with HomeSpan's [pairing setup code](https://github.com/HomeSpan/HomeSpan/blob/master/docs/UserGuide.md)
5. Disconnect it, and connect it to its permanent 24V DC supply

## Wiring

Each switch button gets one relay. The relay's COM goes to the switch's common contact, and its NO (normally open) goes to the button's contact.

![Wiring diagram: the T-Relay's four relays, two wired to the KLI 311 window switch and two to the KLI 312 blind switch, with 24V DC in](https://user-images.githubusercontent.com/27014359/219018425-351ac0a4-297d-4795-9bf8-c9a9cbdb733a.png)

<img width="241" alt="The back of a Velux wall switch's circuit board, with three wires soldered to the button contacts" src="https://user-images.githubusercontent.com/27014359/219016849-457cc7b6-b6e8-4220-a6d3-c92fa4e376ec.png">

## Troubleshooting

1. **The board won't connect to your computer?** Check you've followed LilyGo's [installation instructions](https://github.com/Xinyuan-LilyGO/LilyGo-T-Relay).
2. **Still won't connect?** Make sure you're going through the serial adapter. I forgot this more times than I'd like to admit.
3. **Apple Home can't find it, or it drops out?** Wi-Fi range to the board makes a big difference.
4. **Testing pairing?** a laptop found the device more reliably than a phone.

## License

[MIT](LICENSE)
