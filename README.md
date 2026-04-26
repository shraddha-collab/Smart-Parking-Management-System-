*Entry* :When a vehicle enters, it is checked against parking capacity.
If space is available → vehicle is added to the linked list (parked list).
If full → exception is thrown and vehicle is added to waiting queue.t-Parking-Management-System-

*Exit*: System searches vehicle in parked list.
If found → removed and pushed into stack (recent exits).
If not found → “Invalid Ticket” message is shown.

*Search*: Used to search a vehicle number in a generic way.
Makes system reusable for different data types.


Data Structures used: 
Linked list 
Stack 
Vector ..
