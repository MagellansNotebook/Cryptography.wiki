**Hashing** is a one-way function that encrypts an string but it cannot be decrypted. Most hashing algorithm (SHA,RIPEMD) came from the MD4 family. Ronald Rivest developed the precise rule to allow very easy software application. The succeeding hash algorithms have 32 bit variables using bitwise Boolean logical function (OR, AND, XOR). 

There are several steps in hashing a variable:

**Step 1: Create 5 Variable**

_output_

var0 = '11111110001010101100000010101010'

var1 = '00010101000011110101001010100101'

var2 = '10101000101010101010000111110000'

var3 = '01010101011100000111111010101101'

var4 = '11100000111111101010101111100011'

These variables will be use to combine with the input string. The variables will help create much more random outcome.

**Step 2: Convert to ASCII**

Convert the input string into ASCII.

_output_

input = 'Password', P = 80, a = 97, s = 115, s = 115, w = 119, o = 111, r = 114, d = 100

**Step 3: Convert to Binary**

_outpu_

input = 'Password', P = 1010000, a = 1100001, s = 1110011, s = 1110011, w = 1110111, o = 1101111, r = 1110010, d = 1100100

**Step 4: Padd zero**

Add '1' bit to the end of the original input string followed by a multiple zero of 447 bits.

_output_

* 10100001100001111001111100111110
* 11111011111110010110010010000000
* 00000000000000000000000000000000
* 00000000000000000000000000000000
* 00000000000000000000000000000000
* 00000000000000000000000000000000
* 00000000000000000000000000000000
* 00000000000000000000000000000000
* 00000000000000000000000000000000
* 00000000000000000000000000000000
* 00000000000000000000000000000000
* 00000000000000000000000000000000
* 00000000000000000000000000000000
* 00000000000000000000000000000000

**Step 5: Add 64 bit field**

Convert the length of the original message into binary. Then add zero to the left until the total length of the input string is 64 bits.

_output_

length = 'Password' = 8

binary = 0000000000000000000000000000000000000000000000000000000000001000

Add the result into the padded output string.

* 10100001100001111001111100111110
* 11111011111110010110010010000000
* 00000000000000000000000000000000
* 00000000000000000000000000000000
* 00000000000000000000000000000000
* 00000000000000000000000000000000
* 00000000000000000000000000000000
* 00000000000000000000000000000000
* 00000000000000000000000000000000
* 00000000000000000000000000000000
* 00000000000000000000000000000000
* 00000000000000000000000000000000
* 00000000000000000000000000000000
* 00000000000000000000000000000000
* 00000000000000000000000000000000
* 00000000000000000000000000001000

**Step 6: Bit shift Function**

Select individual 32 bit string and perform a bit-shift function. Run the function until all 32 bit string has been shifted.

_output_

right shift = 10100001100001111001111100111110

result = 01000011000011110011111001111101

**Step 7: XOR function**

Apply a XOR function on every 32 bit string until the final output is a single 32 bit word.

_output_

XOR = ['00100001100001111001111100111111', '11110111111100101100100100000001']

result = '11010110011101010101011000111110'

**Step 8: Combine with Variable**

Combine the result with the 5 variables using AND, OR and XOR logic function.

**Step 9: Convert the variables into hexadecimal string**

_output_

result = 'Password' hash = 'c391c6fe1e127da7e8f7f7394117f368'

The steps show the basic process of hashing a string value. Other hashing application/hardware has more complex process and iteration. Hashing is mainly used for security purposes like digital signature and other form of authentication. 



