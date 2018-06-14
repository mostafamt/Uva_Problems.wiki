## UVa 11078 - Open Credit System
**Difficulty** : Hard <br>
from the first sight for this problem you can say let's code two nested loop and compare all pairs , but this solution will get TLE ( Time Limit Exceeded ) , so you will need a faster algorithm .<br>
### so what is the faster algorithm ? 
by some thinking , you can or not proof that max difference = max element - x . <br>
In this case you can loop for value x only that make difference as max as possible .<br>
**note that** : max element is max for its left elements only , not for all test case inputs .<br> 
you will go from right to left and keep max as a maximum , so max is max for its left values .<br>
### proof
to proof that (proof you will need max element) :  let's divide that to three cases ascending , descending and mix . <br>
in descending sequence : you need max differnece = max element - min element . answer > 0 <br>
in ascending sequence : you need min gap , the next number is greater than the current number , so you need the current number greater . greater number = max element . note that in this case answer will be < 0 <br>
in mix ascending and descending : you need max difference , can be > 0 , so you will treat it as a descening sequence . <br>
### solution link 
[ https://github.com/mostafamt/Uva_Problems/blob/master/uva11078.cpp ](https://github.com/mostafamt/Uva_Problems/blob/master/uva11078.cpp)

***


## UVa 11565 - Simple Equations
**Difficulty** : Medium <br>
In this problem you can drive the boundaries for x , y and z from the third equation .<br>
x^2 + y^2 + z^2 = C <br>
you can assume that : x is the greatest and y = z = 0 , then <br>
x^2 = C , x^2 = the greatest value for C = 10000 , then <br>
x = sqrt(10000) = 100 . so you can iterate from -100 to 100 . <br>
although you can drive a bit faster algorithm <br>
from the second equation : x * y * c = B . <br>
you can assume that : x = y = z , then x*x*x = B , then X^3 = B .<br>
x = sqrt3(B) , x = sqrt(10000) = 22 .<br>
but note that you can't iterate form -22 to 22 . why ? <br>
because it is the greatest value if x = y = z , but this not exist .<br>
you can say that : only the greatest value from the three values x , y and z must to be smaller than or equal 22 . <br> 
so you can choose one value from x , y and z and give it [-22,...,22] . but note that : you need the smaller value <br>
first , so we can put it first .<br>
### solution link 
[https://github.com/mostafamt/Uva_Problems/blob/master/uva11565.cpp](https://github.com/mostafamt/Uva_Problems/blob/master/uva11565.cpp)
 
***
## Uva 11742 - Social Constraints
**Difficulty** : Easy <br>
c++ algorithm contains next_permutaion() method , with this method ,life is good and the problem is super easy.<br>
without this method you can spend more than hour to solve this problem any may be you can't solve it .<br>
so c++ STL is a big deal . it makes problem solving easier by its methods and tricks .<br>