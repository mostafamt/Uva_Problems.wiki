## Uva 11254 Consecutive Integers
to solve this problem , you should this trick : <br>
if you have equation which have two unknown variables and want to get combination of these two variables to solve it , <br> you may think that you have two nested loop to generate all solutions .<br>
but if you given some relation between these two variables , this will change .<br>
you are given two variable but you asked to make one variable as minimum as possible . <br>
you can set this variable in one side and the other terms in the other side .<br>
like : 2 * sum = 2 * a * n + n*n - n , you are given sum . n and a are unknown , but it's asked to make 'a' as minimum as possible <br>
you can set a in one side : a = ( 2 * sum - n * n + n ) /  ( 2 * n ) <br>
you have to make a as minimum as possible . <br>
so you think to make n as maximum as possible to get it .<br>
by this you can iterate by o(n) = n .

you should know that :  <br>
sum of consecutive integers = (n/2) * ( 2 * a + ( n-1 ) * d ) , where : <br>
a : the first integer in the sequence .<br>
d : the gap between each two consecutive integers. <br>
n : the number of integers "terms" . <br>
<br>
in this problem , d = 1 , so this equation will be : sum = (n/2) * ( 2 * a + n -1 ) <br>
2 * sum = n * ( 2 * a + n - 1 ) <br>
the first term is a and the last is a+d*(n-1) = a +n-1 . <br>
<br>
you may wonder why he iterate from sqrt( 2 * sum ) ? <br>
you want to iterate from point that makes a as minimum as possible , where a > 0 . <br>
2 * sum - n*n = 0 . <br>
n^2 = 2 * sum . <br>
n = sqrt( 2 * sum ) <br>
if you substitute by n = sqrt( 2 * sum ) , it will give a = 1/2 .<br>
okay this value is good to start from , although you pick another value for n to start , but this is simple .<br> 

solution : <br>
[https://github.com/mostafamt/Uva_Problems/blob/master/uva11254.cpp](https://github.com/mostafamt/Uva_Problems/blob/master/uva11254.cpp)
