Number Systems – Decimal, Binary, Octal and Hexadecimal
The article talks about four different number systems. 
Number System 	        Represented by:
Base 10 (Decimal)	Numbers 0-9 
Base 2 (Binary)	        Numbers 0 & 1 
Base 8 (Octal) 	        Numbers 0-7 
Base 16 (Hexadecimal) 	Numbers 0-9 & letters A-F 

Since the binary number system is based on zeros and ones each position is worth times more than the previous (hence the name base 2). In base 8 you can only use numbers 0-7 so 1010 is 12 in base 8 (octal). Zero is arguably one of the most important numbers because of its place holding power. 
This article was very helpful in helping me understand how different number systems like binary and hexadecimal work. I recommend anyone who wants to learn about these number systems to give this article a read. It really simplified the material and now I can safely say I understand the basic rules of these number systems. 
Hexadecimal Notation 
A single hex digit can be represented by 4 binary digits. 
Decimal	Hex
0	0
1	1
2	2
3	3
4	4
5	5
6	6
7	7
8	8
9	9
10	A
11	B
12	C
13	D
14	E
15	F

0X & 0x both represent the use of hexadecimal numbers. You can write hexadecimal numbers in either lower case or uppercase (1b is the same as 1B)
0x3C to Base 10. Break up 3 and C, write down the binary value for each, then combine the values and find decimal value! 
•	3=0011b 
•	C=1210=1100b
•	00111100b=4+8+16+32=6010
To convert binary to hexadecimal spilt the binary digit into 4’s.
•	00110110b
•	0011=3 0110=6
•	=36h
Reading this article really helped me to understand how to convert from and to hexadecimal. The reading was very easy to understand and was very concise which I enjoyed. I suggest people to read this article if they are having trouble understanding how hexadecimal works. 

Signed and Unsigned Numbers 
Binary numbers are vital in the world of computers for storing and processing information. Word is the amount of data a computer can process in a single go. The most important bit is the left-most, as you go to the right, they are slightly less significant. The rightmost bit is the least important. Most computers nowadays are 64-bit, a big improvement from the 32-bit systems. Unsigned encoding is every number between 0 & 232-1. 
Computers use two’s complement encoding to represent negative values. If the leftmost bit (aka sign bit) is 1 the value is negative and if the sign bit is 0 the value is positive. 
•	1101 (Binary) = 1310
Using two’s complement encoding the value is -3
1.	(-1 X 23)+(1 X 22)+(0 X 21)+(1 X 20)= -8+4+0+1=-3
To convert an unsigned number to a number with more bits just add 0s to the left of the number. This is called zero extension
16-bit – 0000 0000 0000 1100 
To get this 16-bit number converted to 32-bit you simply just add 0s (16 times in this case) until you have 32 digits 
32-bit – 0000 0000 0000 0000 0000 0000 0000 1100 
When you need to extend two’s complement number you use sign extension.
•	810=0000 0000 0000 10002
1.	Flip all zeros to ones and all ones to zeros. 
•	1111 1111 1111 01112 
2.	Add 12 to above 
•	-810= 1111 1111 1111 10002 (Two’s complement number) 
3.	Copy sign bit 16 times the leftmost number, (1 in this case) 
•	1111 1111 1111 1111 1111 1111 1111 10002
While I was reading this article, I was super confused about some of the content. However, after reading it over a few times and after writing this section of the journal I feel like I have a good grasp on the content. I always wondered what they meant by 32-bit or 64-bit systems, I knew that most systems are moving towards 64-bit, but I had no idea what that meant, but now I do! I also learned that for negative values you use Two’s complement encoding.

Binary Numbers and Base Systems as Fast as Possible
This video re-explained the basic concepts of base 10 and base 2. He also stated that the reason why base 10 is the most common is that humans have 10 fingers. Alphanumeric is when a number system uses both numbers and letters such as the hexadecimal number system. He also discussed how URL shorteners work. 
