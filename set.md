#set

The set command has only one use, and that is to write data to memory (RAM).
The commands fist parameter is the register you wish to write data to.
Parameter 2 is the write operation you wish to use, this may be a math calculation, an integer, a returned value etc...
Any parameter after that is determined by the second parameter.

###Operators

## BYTE
Allocated Bytes | Minimum Input | Maximum Input
------------- | ------------- | -------------
1 | 0 | 255 

####Usage/Example
```
set 0 BYTE 123
```
In the above code, we set the 1 byte of data located at the register (represented by 0) to byte 123 (01111011 in binary).

## INT16
Allocated Bytes | Minimum Input | Maximum Input
------------- | ------------- | -------------
2 | 0 | 32767

####Usage/Example
```
set 0 INT16 12345
```
In the above code, we set the 2 bytes of data located at the register (represented by 0) to 12345 in binary.

## INT32
Allocated Bytes | Minimum Input | Maximum Input
------------- | ------------- | -------------
4 | 0 | 2147483647

####Usage/Example
```
set 0 INT32 1234567890
```

## INT64
Allocated Bytes | Minimum Input | Maximum Input
------------- | ------------- | -------------
8 | 0 | 9223372036854775807

####Usage/Example
```
set 0 INT64 9223372036854775807
```