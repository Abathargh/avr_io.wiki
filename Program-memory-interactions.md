The `avr_io/progmem` module provides utilities to interact with program memory in AVR chips. This module provides primitives useful to store data in program memory, retrieve it and manipulate it.

## Storing data in program memory

The `progmem` macro allows the user to define a new symbol containing data to be allocated in program memory. This can be used to store numbers, strings or any other object there, with the same macro.

Note that if storing objects containing string fields, the `cstring` type must be used, as the `string` type is  currently not supported for progmem objects.

```nim
progmem(testFloat, 11.23'f32)             # floats
progmem(testInt1,  12'u8)                 # 8-bit integers
progmem(testInt2,  13'u16)                # 16-bit integers
progmem(testInt3,  14'u32)                # 32-bit integers
progmem(testStr, "test progmem string\n") # strings

type 
  foo = object
    f1: int16
    f2: float32

  bar = object
    b1: bool 
    b2: cstring 

progmem(testObj1, foo(f1: 42'i16, f2: 45.67))
progmem(testObj2, bar(b1: true, b2: "test string in object\n"))
```

### Progmem arrays

The `progmemArray` macro allows the user to define a new symbol containing an array of values to be allocated in program memory. Note that the type of the data is inferred from the first element of the array, as usual.

```nim
progmemArray(testArr, [116'u8, 101, 115, 116, 32, 97, 114, 114, 97, 121, 10])
```


You can also reserve a block of program memory of size `size`, containing objects of type `type`, use the `progmemArray(type, size)` macro. This is particularly useful when wanting to embed metadata within your binaries.

```nim
progmemArray(testNonInitArr, uint8, 10)
```

## Accessing data stored in program memory

Data stored in program memory can be accessed in different ways depending on the type of data.

To get the contents of a progmem variable, you just dereference said variable through the `[]` operator:

```nim
# sendData sends data through uart as its ASCII representation

sendData(testFloat[])
sendData(testInt1[])
sendData((testInt3[])
```

The same applies for progmem objects:

```nim
sendData(testObj1[].f1)
sendData(testObj1[].f2)
sendData(testObj2[].b1)
sendData(testObj2[].b2)
```

### Progmem array utilities

Progmem arrays can be accessed in a variety of ways. You can dereference them and get a copy of the whole array:

```nim
sendData(testArr[])
sendData(testNonInitArr[])
```

This works for progmem strings too: dereferencing one will yield an object of array[S, cchar] type:
```nim
sendData(testStr[]) 
```nim

Progmem arrays can also be indexed, by using an offset as when indexing normal arrays:

```nim 
sendData(testArr[0])
sendData(testArr[1])
sendData(testArr[2])
sendData(testArr[3])
```
Finally, they can also be iterated, which makes them easier and safer to use:

```nim
for num in progmemIter(testArr):
  sendData(num)
```
