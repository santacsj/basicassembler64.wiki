## Variables

### Locate or create variable, PTRGET

```
45/46
	variable name
(ac/xr)
	pointer to next variable desc checked, (low/high byte), (2d) points to the start of vartab
yr
	0
```
```
jsr b0ef
```
```
(47)
	address to the data low byte of variable desc
(ac/yr)
	same as (47)
```

### Create variable, NOTFNS

```
45/46
	variable name
```
```
jsr b11d
```
```
(47)
	address to the data low byte of variable desc
(ac/yr)
	same as (47)
```


## Temporary string descriptors

19 - 21
: three temporary string descriptors

(16)
: next available, 1 byte zero page pointer

(17)
: last active, 1 byte zero page pointer, $16 when (16) is $19

### Allocate temporary string descriptor
```
jsr b4ca
```

### Deallocate temporary string descriptor
```
jsr b6db
```

## Strings

### Print zero terminated string, STROUT

Not the best, as it allocates string descriptors in the BASIC variable area.

```
(ac/yr)
 	pointer to a zero terminated string
```
```
jsr ab1e
```

### Print string

```
$22/23
 	pointer to string
ac
        string length
```
```
jsr ab24
```


### Allocate and assign string variable, LET

* allocate space for string pointed by (64) in active string area
* copy string pointed by (64) to allocated space in active string area
* calls $b6db to deallocate a temporary string descriptor
* point string descriptor pointed by (49) to allocated space in active string area

```
(64)
	pointer to the current string to be assigned to (49)
(49)
	pointer to where the new string descriptor is to be copied
```
```
jsr aa52
```

## Arrays

### Create array

Never JSR to this routine as it pushes the return address on top of the dimension data and causes a OOME.
It ends with an RTS if 0c is not zero (our case) so if you want it to return to a specific location push the return address
on the stack before the dimensions and jmp to the routine. e.g. to RTS to C00F push C0, then 0E (0F - 1).

```
45/64
	variable name
0b
	number of dimensions
0c
	$40, bit 6 set for explicit array creation aka DIM
	$00, bit 6 clear for implicit array creation
(5f)
	pointer to start of memory area for array descriptors,
        should be equal to (31), the pointer to end of arraytab, when creating new
stack
	00 high byte of RTS address
	00 low byte of RTS address - 1
	00 high byte of first dimension
	00 low byte of first dimension
	...
	00 high byte of last dimension
	00 low byte of last dimension
    --> sp 

	e.g. for an array of (3) and RTS to C00F this is
	C0
	0E
	00
	03
    --> sp
```
```
jmp b261
```

### Locate or create array, create array case

```
45/64
	variable name
0b
	number of dimensions

stack for array of (1, 3, 5):
	00 high byte of RTS address
	00 low byte of RTS address - 1
	00
	01
	00
	03
	00
	05
	40 see ora of 0e and 0c, stores it to 0e and the value of 0e ANDed with $7f to 0c
	00 see 0d, stores it to 0d
    --> sp

	ora of 0c and 0e
		$40, bit 6 set for DIM
		$00, bit 6 clear for implicit (size of 11)
	0d
		$ff if string
		$00 if numberic
```
```
jmp b20e
```

### Locate or create array, locate existing array and address data element case

```
45/64
	variable name
0b
	number of dimensions

stack for array of (1, 3, 5):
	00 high byte of RTS address
	00 low byte of RTS address - 1
	00
	01
	00
	03
	00
	05
	00 see ora of 0e and 0c, store to 0e and store value of 0e ANDed with $7f to 0c
	00 see 0d, store to 0d
    --> sp

	ora of 0c and 0e
		$00, should be zero to address data element
	0d
		$ff for string
		$00 for numeric
```
```
jmp b20e
```
```
(47)
	pointer to the data element
(yr/ac)
	same as (47)
```
