# Binary Protocol
The binary protocol is used by connecting to TCP port 6001 on uscv2.naviensmartcontrol.com. 

## Request Types
Initial Connection Request, State Request, Device Control Request, Trend Sample Monthly Request, Trend Sample Yearly Request
 
## Response Types
Channel Information Response, State Response, Device Control Response, Trend Sample Monthly Response, Trend Sample Yearly Response

## Initial Connection Request
Upon initial connection, a request containing the authenticated username $iPhone1.0$ and deviceID (a.k.a GID in the [requestDevicelist](https://github.com/rudybrian/PyNavienSmartControl/wiki/REST-API#requestdevicelist) REST API response) must be sent. Unlike the remaining binary API requests and responses, the initial request itself must be encoded in ASCII.  

Example
```
00000000  75 73 65 72 6e 61 6d 65  24 69 50 68 6f 6e 65 31    username$iPhone1
00000010  2e 30 24 31 32 33 34 35  36 37 38 39 31 32 33 34    .0$1234567891234
00000020  35 36 37                                            567
```

## Channel Information Response
Upon successfully submission of the Initial Connection Request, the binary protocol will respond with a Channel Information Response such as the following

#### Example
```
00000000  XX XX XX XX XX XX XX XX  01 01 0e 00 04 01 00 00
00000010  01 00 00 00 00 00 01 00  00 02 02 00 00 01 00 00
00000020  00 00 00 01 00 00 02 03  01 01 02 62 b6 20 20 03
00000030  01 00 00 01
```
### Common Response Header
Of this, the first 12 bytes are the Common Response Header consisting of the following
#### deviceID
Description: An 8 byte unique ID used in all requests and responses. The first 6 bytes are the NaviLink's MAC address  
Example: `01 02 03 04 05 06 07 08` (Denoted as _XX XX XX XX XX XX XX XX_ in the sample capture above)

#### countryCD
Description: A one byte country code designation  
Example: `01`

#### controlType
Description: A one byte ID identifying the message type (as specified in the ControlType enum)  
Example: `01` corresponding with the ControlType.CHANNEL_INFOMATION enum

#### swVersionMajor
Description: A one byte value of the software version major number
Example: `0e` = 14 dec

#### swVersionMinor
Description: A one byte value of the software version minor number
Example: `00` = 0 dec


## State Request
## State Response

## Device Control Request
## Device Control Response

## Trend Sample Monthly Request
## Trend Sample Monthly Response

## Trend Sample Yearly Request
## Trend Sample Yearly Response