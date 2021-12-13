# Basic Terminology

- ASCII: American Standard Code for Information Interchange's character encoding scheme.
- Baud Rate: Speed to transmit and receive the data.
- Transmit (Tx): Data Out or TXO.
- Receive (Rx): Data In or RXI.
- COM Port (Serial Port): Serial Communication Port.
> COM1
> COM2
> ...
- TTY: Teletypewriter or teletype. Mac and Linux tty is equivalent to 'COM port' on Windows.
> /dev/ttyM0
> /dev/ttyM1
> ...

Data, Stop, and Parity Bits - Each packet of data sent to and from the terminal has a specific format. These formats can vary, and the settings of your terminal can be adjusted accordingly to work with different packet configurations. One of the most common configurations you'll see is 8-N-1, which translates to 8 data bits, no parity bit, and one stop bit.

- Flow Control - is controlling the rate at which data is sent between devices to ensure that the sender is not sending data faster than the receiver can receive the data.
- Serial Port Profile (SPP) - Bluetooth profile that allows for serial communication between a Bluetooth device and a host/slave device. 

Open Device Manager (Windows)
```sh
devmgmt.msc
```