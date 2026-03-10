# Secure Polling Booth Using RFID and Live Vote Tracking

## Overview

The **Secure Polling Booth Using RFID and Live Vote Tracking** system is
an IoT-based electronic voting solution designed to improve security,
transparency, and efficiency in elections.

This project uses **RFID authentication, PIN verification, IoT
monitoring, and GSM communication** to ensure that each voter can vote
only once while maintaining real-time vote tracking.

The system aims to overcome issues present in traditional voting systems
such as: - Vote tampering - Proxy voting - Multiple voting attempts -
Lack of transparency in vote counting - Security vulnerabilities in
electronic voting machines

------------------------------------------------------------------------

## Features

-   **RFID-based voter authentication**
-   **Two-Factor Authentication**
    -   RFID card scan
    -   4-digit PIN verification
-   **Live Vote Tracking using Blynk IoT**
-   **SMS Confirmation via GSM module**
-   **One-Time Voting with RFID**
-   **LCD instructions for easy voter interaction**

------------------------------------------------------------------------

## System Architecture

### Components

-   Arduino Microcontroller (ATmega328)
-   RFID Reader
-   RFID Cards
-   3x4 Matrix Keypad
-   Push Buttons for candidate selection
-   16x2 LCD Display
-   GSM Module (SIM800L)
-   ESP8266 IoT Module
-   5V Power Supply

### Workflow

1.  Voter scans their RFID card.
2.  System verifies the card with the stored database.
3.  Voter enters their 4-digit PIN.
4.  After authentication, voter selects a candidate using push buttons.
5.  Vote is recorded and updated in the Blynk IoT platform.
6.  Voter receives SMS confirmation via GSM module.

------------------------------------------------------------------------

## Hardware Requirements

-   Arduino Uno / ATmega328
-   RFID Reader Module
-   RFID Tags
-   16x2 LCD Display
-   3x4 Keypad
-   Push Buttons
-   ESP8266 WiFi Module
-   GSM Module (SIM800L)
-   5V Power Supply

------------------------------------------------------------------------

## Software Requirements

-   Arduino IDE
-   Blynk IoT Platform
-   Embedded C / Arduino Programming
-   GSM Communication Library
-   RFID Library

------------------------------------------------------------------------

## Results

The system successfully demonstrated: - Secure authentication using RFID
and PIN - Prevention of proxy voting - Real-time vote tracking - SMS
confirmation after voting - Transparent vote counting

------------------------------------------------------------------------

## Future Enhancements

-   Blockchain integration for secure vote storage
-   Cloud-based monitoring dashboard
-   Offline vote backup using SD cards
-   Solar-powered polling booths
-   Multilingual and voice-assisted interface

------------------------------------------------------------------------

## Applications

-   Government elections
-   College elections
-   Corporate voting systems
-   Online polling platforms

------------------------------------------------------------------------

## Conclusion

The proposed system enhances the security and transparency of electronic
voting. By combining **RFID authentication, IoT monitoring, and GSM
communication**, the system ensures a reliable and tamper-proof voting
process.

------------------------------------------------------------------------

## License

This project is developed for educational and research purposes.
