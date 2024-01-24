# BASIC Calls

## Variables

---
### Locate or create variable, PTRGET

```
45/46
	variable name
ac
	low byte, addr of next variable desc checked, (2d) points to the start
xr
	high byte, addr of next variable desc checked
yr
	0
```
```
jsr b0ef
```
```
(47)
	address to the data low byte of variable desc
ax/yr
	low/high byte, see (47)
```

---
### Create new variable descriptor, NOTFNS

```
45/6
	variable name
```
```
jsr b11d
```
```
(47)
	address to the data low byte of variable desc
ac/yr
	low/high byte, see (47)
```

## Strings

---
### Print zero terminated string, STROUT

```
ac
 	string address, low byte
yr
	string address, high byte
```
```
jsr ab1e
```
---
### Temporary string descriptors

```
	19 - 21 - 3 string descriptors
	(16) - next available
	(17) - last active, $16 if first is the next available i.e. (16) is 19
```
allocate temp string descriptor
```
jsr b4ca
```
deallocate temporary string descriptor
```
jsr b6db
```

---
### Allocate and assign string, LET
	- allocate space for string pointed by (64) in active string area
	- copy string pointed by (64) to active string area
	- deallocate 1 temporary string descriptor
	- set string descriptor pointed by (49)

```
(64)
	pointer to the current string to be assigned to (49)
(49)
	pointer to where the new string descriptor is to be copied
```
```
jsr aa52
```

Note:
calls $b6db to deallocate a tmp string desc

---
### Create array

```
45/6
	variable name
0b
	number of dimensions
0c
	$40, bit 6 set for DIM explicit array creation
		bit 6 clear for implicit array creation
(5f)
	pointer to start of memory area for array descriptor
		this should be end of arraytab if creating new, (31)
stack
--> sp
	00 low byte of last dimension
	00 high byte of last dimension
	...
	00 low byte of first dimension
	00 high byte of first dimension
	00 low byte - 1 of RTS address
	00 high byte of RTS address

	e.g. for (3) and RTS to C00F this is
	sp ->
		03
		00
		0E
		C0
```
```
branch or jmp b261
```
Note:
	Never JSR to this routine as it pushes the return address
	on top of the dimension data and causes a crash

	It ends with an RTS if 0c is not zero (our case)
	so if you want it to return to a specifi location
	push the return address on the stack before the dimensions
	and jmp to the routine. e.g. to RTS to C00F push C0, then 0E (0F - 1)


---
### Locate or create array, step 17, create array

```
45/6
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
	40 see ora of 0e and 0c, store to 0e and store value of 0e ANDed with $7f to 0c
	00 see 0d, store to 0d
--> sp
```
```
jmp b20e
```
Note:
	ora of 0c and 0e
		$40, bit 6 set for DIM
		$00, bit 6 clear for implicit (size of 11)
	0d
		$ff if string
		$00 if numberic

---
### Locate or create array, step 17, locate existing array and address data element

```
45/6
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
```
```
jmp b20e
```
```
(47) and ac/yr
	pointer to the data element
```
Note:
	ora of 0c and 0e
		$00, should be zero to address data element
	0d
		$ff if string
		$00 if numberic




