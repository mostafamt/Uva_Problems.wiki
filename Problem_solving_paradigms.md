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

 