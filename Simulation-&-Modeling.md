# Tools

Arduino Simulation - PICSimLab (https://lcgamboa.github.io/)

Null Modem - Com0Com (http://com0com.sourceforge.net/)

# Setup
Setup and run Com0Com, creating a Virtual Com Port Pair. Com0Com will act as a null modem cable between the two allowing PICSimLab to stream over serial to DCS BIOS

To deploy code onto PICSimLab, create the program using your IDE of choice (Arduino IDE, Visual Studio) and compile as a Hex file. Use the Load HEX file function in PICSimLab to deploy the code and the simulation will start automatically.

Note: Make sure PICSimLab and DCS BIOS are connected to either end of the virtual Null Modem i.e. Comm3 + Comm4