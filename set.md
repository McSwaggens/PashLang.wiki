The set command has only one use, and that is to write data to memory (RAM).
The commands fist parameter is the register you wish to write data to.
Parameter 2 is the write operation you wish to use, this may be a math calculation, an integer, a returned value etc...
Any parameter after that is determined by operator (second parameter)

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

## QMATH - Quick Math

Notes:
- Performs a basic mathematical operation with 2 numbers
- Requires a byte context (1, 2, 4, 8)
- You can use an integer lower than the required byte context, but not higher.
####Usage/Example
64 bit integers
```
set 0 INT64 10
set 1 INT32 2
set 2 QMATH 8 0*2
```
Note in the code above we are allowed to use a 32bit integer in an 8 byte (64 bit) context.


32 bit integers
```
set 0 INT32 10
set 1 INT32 2
set 2 QMATH 8 0*2
```


16 bit integers
```
set 0 INT64 10
set 1 INT32 2
set 2 QMATH 8 0*2
```

The code in the examples above all return 20

## PTR - Pointer

The Pointer (PTR) operator changes the current registers address to another registers address

####Usage/Example
```
set 0 INT32 111
set 1 INT32 222
set 1 PTR 0
set 0 INT32 333
calib Standard cout_num 1
```

The above code will print out 333

## VOP - Value Of Pointer

The VOP operator copies the data from another register.

####Usage/Example
```
set 0 INT32 1
set 1 VOP 0
set 0 INT32 2
calib Standard cout_num 0
```
The example above will print out the value of 1.
