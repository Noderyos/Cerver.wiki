# Custom data types

### <u>Var Int</u>

Variable int is a way to store and send int value with a minimum of bytes

For each byte, the MSB indicate if there is a next byte, the other seven are the value

Ex :
> To store 114 :<br>
> 01110010<br>
> 0 : has no other byte to read<br>
> 1110010 : The value : 112<br>

> To store 634 :<br>
> 10000100 01111010<br>
> 1 : has other byte to read<br>
> 0000100 : The value : 4<br>
> 0 : has no other byte to read<br>
> 1111010 : The value : 122<br>
> To get final result we just need to do this : `(4<<7) | 122`

### <u>Var Long</u>

Same as Var int but to store a long

### <u>Bytes (or String)</u>

This custom data type allow us to implement a little checksum and facilitates communication via network

Data structure

| Size    | Data          | Checksum      |
| ------- | ------------- | ------------- |
| Var int | Bytes (char*) | 1 byte (char) |

/!\ `Size` is the size of data only<br>
/?\ `Checksum` corresponds to all `Data` bytes XORed together

### <u>Other data types</u>

All other data types are in big-endian


# Packet Structure

| Size    | Packet ID     | Packet Data   |
| ------- | ------------- | ------------- |
| Var int | 1 byte (char) | Bytes (char*) |

/!\  Here, Size corresponds to the `Packet Data` length + `Packet ID` length (which is one byte no matter what packet it is)

# Packets sequences

## List files

1. **C** &rarr; **S**: List files Request
1. **S** &rarr; **C**: List files Response

## Get a file

1. **C** &rarr; **S**: Get file Request
1. **S** &rarr; **C**: Get file Response

# Protocol packets description

## List files Request

| Packet ID | Bound To | Field Name | Field Type    | Notes                             |
| --------- | -------- | ---------- | ------------- | --------------------------------- |
| 0x00      | Client   | Path       | String        | Path where you want to list files |

## List files Response

| Packet ID | Bound To | Field Name | Field Type    | Notes                                  |
| --------- | -------- | ---------- | ------------- | -------------------------------------- |
| 0x00      | Server   | Files      | String        | List of files separated by a null byte |

## Get file Request

| Packet ID | Bound To | Field Name | Field Type    | Notes                            |
| --------- | -------- | ---------- | ------------- | -------------------------------- |
| 0x01      | Client   | File Name  | String        | Full path of the file to get     |

## Get file Response

| Packet ID | Bound To | Field Name | Field Type    | Notes               |
| --------- | -------- | ---------- | ------------- | ------------------- |
| 0x01      | Server   | Content    | Data          | Content of the file |
