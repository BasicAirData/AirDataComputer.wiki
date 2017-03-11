###ToDo

Complete communication format definition and library

###Communication format of the unit
[Odf file](https://github.com/BasicAirData/AirDataComputer/blob/master/Software/Documentation/ADC%20Common%20Message%20Set.odt)

BasicAirData – Air Data Computer

Communication Protocol - Common Message Set

Draft Version – 2017 01 04

|     |              |                      |                                                           |
|-----|--------------|----------------------|-----------------------------------------------------------|
| ID  | Field String | Field Name           | Description                                               |
| 0   | HBQ          | HEARTBEAT\_REQ       | Check if the system is present and responding             |
| 1   | HBA          | HEARTBEAT\_ASSERT    | Answer about the system presence                          |
|     |              |                      |                                                           |
| 2   | TMS          | TIME\_SET            | Set date and time of the ADC                              |
| 3   | TMQ          | TIME\_REQ            | Ask for date and time                                     |
| 4   | TMA          | TIME\_ASSERT         | The Datetime                                              |
|     |              |                      |                                                           |
| 5   | STS          | STATUS\_SET          | NOT IMPLEMENTED                                           |
| 6   | STQ          | STATUS\_REQ          | Ask for ADC configuration status                          |
| 7   | STA          | STATUS\_ASSERT       | The Status                                                |
|     |              |                      |                                                           |
| 8   | DTS          | DATA\_SET            | NOT IMPLEMENTED                                           |
| 9   | DTQ          | DATA\_REQ            | Ask for the ADC sensors data                              |
| 10  | DTA          | DATA\_ASSERT         | The Sensors data                                          |
|     |              |                      |                                                           |
| 11  | SFS          | STATUS\_FREQ\_SET    | Set the ADC to send the Status at the specified frequency |
| 12  | SFQ          | STATUS\_FREQ\_REQ    | Ask for the ADC Status Frequency                          |
| 13  | SFA          | STATUS\_FREQ\_ASSERT | The Status Frequency                                      |
|     |              |                      |                                                           |
| 14  | DFS          | DATA\_FREQ\_SET      | Set the ADC to send the Data at the specified frequency   |
| 15  | DFQ          | DATA\_FREQ\_REQ      | Ask for the ADC Data Frequency                            |
| 16  | DFA          | DATA\_FREQ\_ASSERT   | The Data Frequency                                        |
|     |              |                      |                                                           |
| 17  | LGD          | LOG\_FILE\_DELETE    | Delete the log file                                       |
| 18  | LGQ          | LOG\_FILE\_REQ       | Ask for the SD log file                                   |
| 19  | LGA          | LOG\_FILE\_ASSERT    | A line of the log file                                    |
|     |              |                      |                                                           |
|     |              |                      |                                                           |

Every message string will begin with a “$” character and will end with a “\\n” (newline).

\# 0 – HBQ – HEARBEAT\_REQ

The heartbeat message ask if a system is present and responding.

The remote system will respond with a HEARTBEAT\_ASSERT (\#1).

|     |                   |                                           |
|-----|-------------------|-------------------------------------------|
| 0   | Field String      | $HBQ                                      |
| 1   | description       | The description of the requesting device  |
| 2   | firmware\_version | The version of the communication protocol |

Example:

$HBQ,StatusVisualizer,1

**\# 1 – HBA – HEARBEAT\_ASSERT**

The heartbeat message answer if a system is present and responding.

This message is typically the answer of a HEARTBEAT\_REQ (\#0).

|     |                   |                                           |
|-----|-------------------|-------------------------------------------|
| 0   | Field String      | $HBA                                      |
| 1   | description       | The description of the responding device  |
| 2   | firmware\_version | The version of the communication protocol |

Example:

$HBA,Amaranth,1

****

**\# 2 – TMS – TIME\_SET**

The request to set the remote datetime.

The remote system will respond with a TIME\_ASSERT (\#4).

|     |              |                                                        |
|-----|--------------|--------------------------------------------------------|
| 0   | Field String | $TMS                                                   |
| 1   | year         | Year (4 digits format)                                 |
| 2   | month        | Month (from 01 to 12)                                  |
| 3   | day          | The day of the month, starting from 01                 |
| 4   | hour         | Hour, expressed in the 24 hours format (from 00 to 23) |
| 5   | minutes      | Minutes (from 00 to 59)                                |
| 6   | seconds      | Seconds (from 00 to 59)                                |
| 7   | millis       | Milliseconds (000 to 999)                              |

Example:

$TMS,2016,01,24,13,33,50,000

**\# 3 – TMQ – TIME\_REQ**

Ask for the remote datetime.

The remote system will respond with a TIME\_ASSERT (\#4).

|     |              |      |
|-----|--------------|------|
| 0   | Field String | $TMQ |

Example:

$TMQ

**\# 4 – TMA – TIME\_ASSERT**

The message contains the current datetime of the device.

|     |              |                                                        |
|-----|--------------|--------------------------------------------------------|
| 0   | Field String | $TMA                                                   |
| 1   | year         | Year (4 digits format)                                 |
| 2   | month        | Month (from 01 to 12)                                  |
| 3   | day          | The day of the month, starting from 01                 |
| 4   | hour         | Hour, expressed in the 24 hours format (from 00 to 23) |
| 5   | minutes      | Minutes (from 00 to 59)                                |
| 6   | seconds      | Seconds (from 00 to 59)                                |
| 7   | millis       | Milliseconds (000 to 999)                              |

Example:

$TMA,2016,01,24,13,33,50,000

**\# 5 – STS – STATUS\_SET**

The request to set the status of the remote device.

The remote system will respond with a STATUS\_ASSERT (\#7).

|     |              |      |
|-----|--------------|------|
| 0   | Field String | $STS |
| 1   |              |      |
|     |              |      |
|     |              |      |
|     |              |      |
|     |              |      |
|     |              |      |
|     |              |      |

Example:

$STS,\_\_\_\_\_\_\_\_\_\_\_\_\_

**\# 6 – STQ – STATUS\_REQ**

Ask for the remote status.

The remote system will respond with a STATUS\_ASSERT (\#7).

|     |              |      |
|-----|--------------|------|
| 0   | Field String | $STQ |

Example:

$STQ

**\# 7 – STA – STATUS\_ASSERT**

The message contains the current status of the device.

|     |              |      |
|-----|--------------|------|
| 0   | Field String | $STA |
| 1   |              |      |
|     |              |      |
|     |              |      |
|     |              |      |
|     |              |      |
|     |              |      |
|     |              |      |

Example:

$STA,\_\_\_\_\_\_\_\_\_\_\_\_\_

**\# 8 – DTS – DATA\_SET**

The request to set the data of the remote device.

The remote system will respond with a DATA\_ASSERT (\#10).

|     |              |      |
|-----|--------------|------|
| 0   | Field String | $DTS |
| 1   |              |      |
|     |              |      |
|     |              |      |
|     |              |      |
|     |              |      |
|     |              |      |
|     |              |      |

Example:

$DTS,\_\_\_\_\_\_\_\_\_\_\_\_\_

**\# 9 – DTQ – DATA\_REQ**

Ask for the remote data.

The remote system will respond with a DATA\_ASSERT (\#10).

|     |              |      |
|-----|--------------|------|
| 0   | Field String | $DTQ |

Example:

$DTQ

**\# 10 – DTA – DATA\_ASSERT**

The message contains the current data of the device.

|     |              |      |
|-----|--------------|------|
| 0   | Field String | $DTA |
| 1   |              |      |
|     |              |      |
|     |              |      |
|     |              |      |
|     |              |      |
|     |              |      |
|     |              |      |

Example:

$DTA,\_\_\_\_\_\_\_\_\_\_\_\_\_

**\# 11 – SFS – STATUS\_FREQ\_SET**

The request to set the frequency rate of the remote status messages.

The remote system will respond with a STATUS\_FREQ\_ASSERT (\#13).

|     |              |                                                    |
|-----|--------------|----------------------------------------------------|
| 0   | Field String | $SFS                                               |
| 1   | frequency    | The requested frequency rate (messages per second) |

Example: (set the frequency to 2 Hz)

$SFS,2

**\# 12 – SFQ – STATUS\_FREQ\_REQ**

Query the frequency rate of the remote status messages.

The remote system will respond with a STATUS\_FREQ\_ASSERT (\#13).

|     |              |      |
|-----|--------------|------|
| 0   | Field String | $SFQ |

Example:

$SFQ

**\# 13 – SFA – STATUS\_FREQ\_ASSERT**

The message contains the current frequency rate of the status messages.

|     |              |                                                  |
|-----|--------------|--------------------------------------------------|
| 0   | Field String | $SFA                                             |
| 1   | frequency    | The current frequency rate (messages per second) |

Example: (2 Hz)

$SFA,2

**\# 14 – DFS – DATA\_FREQ\_SET**

The request to set the frequency rate of the remote data messages.

The remote system will respond with a DATA\_FREQ\_ASSERT (\#16).

|     |              |                                                    |
|-----|--------------|----------------------------------------------------|
| 0   | Field String | $DFS                                               |
| 1   | frequency    | The requested frequency rate (messages per second) |

Example: (set the frequency to 20 Hz)

$DFS,20

**\# 15 – DFQ – DATA\_FREQ\_REQ**

Query the frequency rate of the remote data messages.

The remote system will respond with a DATA\_FREQ\_ASSERT (\#16).

|     |              |      |
|-----|--------------|------|
| 0   | Field String | $DFQ |

Example:

$DFQ

**\# 16 – DFA – DATA\_FREQ\_ASSERT**

The message contains the current frequency rate of the data messages.

|     |              |                                                  |
|-----|--------------|--------------------------------------------------|
| 0   | Field String | $DFA                                             |
| 1   | frequency    | The current frequency rate (messages per second) |

Example: (20 Hz)

$DFA,20


