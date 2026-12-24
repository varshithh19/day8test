 Q1. Same word, same object?

Expected op:
true 
false
false

Reason:
s1,s2 show the same object while s3 creates the new string

Actual output:true
false
true

Wrong, because: the third statement is true but i though it is flase

Q2. The missing half:

Expected op:
3.0

Reason:
Java performs division first and we get ans as 3.0 we can change it by changing the line 
double average = (double) total / count; 

Correct op:
3.5

Correct

Q3. Two labels, one object

Expected op:
500
500

Reason:
first, x and y point to the same object. afterwards, y points to a new object, so changing y not affect x.
Actual op:
500
500

correct

Q4. Who speaks last?
Expected op:
A
C
1
Reason:
The finally block executes before, The catch block is not excuted because there is no catch.

Q5. The exception climbs
Expected op:
L2 start
L2 end
Caught in main
Done

Reason:
Dividing by zero causes an exception and L3 start and end are skipped
If level2 had try catch it would handle this exception rather than main

Actual op:
L2 start
L3 start
Caught in main
Done

Wrong

Q6. Checked or unchecked?
1.Checkef
The server can handle it 

2.Unchecked
It is a coding mistake done by the programmer

3.checked
the website should handle all unavailable seats

4.unchecked
it is a overflow and is invalid

Q7. The label decides

No,the code doesnt compile as there is no fetch method in animal and a.fetech() is causing the error
so dog sound method is executed

Output:
woof