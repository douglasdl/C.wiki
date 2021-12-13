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
- Data Bits:
- Stop Bits:
- Parity Bits:
- Flow Control - is controlling the rate at which data is sent between devices to ensure that the sender is not sending data faster than the receiver can receive the data.
- Serial Port Profile (SPP) - Bluetooth profile that allows for serial communication between a Bluetooth device and a host/slave device. 

Open Device Manager (Windows)
```sh
devmgmt.msc
```

Check all ports (Mac/Linux)
```sh
ls /dev/tty*
```