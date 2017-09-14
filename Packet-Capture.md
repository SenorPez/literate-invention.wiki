# Overview
The Project CARS UDP Packet Capture application is designed to run on your network, capturing Project CARS UDP packets on port 5606, and saving them to a file for rebroadcast, further processing, or storage.

# Compatibility
* Project CARS
* Project CARS 2 (Untested, but should be compatible.)

# Capture File Format
The default file format for the Project CARS UDP Packet Capture application conforms to the [PCAPNG Format](http://xml2rfc.tools.ietf.org/cgi-bin/xml2rfc.cgi?url=https://raw.githubusercontent.com/pcapng/pcapng/master/draft-tuexen-opsawg-pcapng.xml&modeAsFormat=html/ascii&type=ascii) with one exception: All file data is written using **little endian** byte ordering as opposed to the byte ordering of the host machine. This is done to match the byte ordering of Project CARS packets which is always little endian and, for efficiency, isn't converted prior to writing.

The file contains:
* Section Header Block: Includes any custom metadata specified by the user. (Coming soon. See upcoming features.)
* Interface Description Block
* A Simple Packet Block for each captured UDP packet:
    * Packet data is never truncated.
    * As specified by the format, packet data is padded to the next 32 byte value.
    * Packets are written in the order they are received by the writer, which may differ from transmission or receiving order.

