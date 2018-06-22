# Uva 11130 Billiard bounces
you should read this problem well to solve it . note that : <br>
1. a ball is launched from the middle of the table .<br>
2. the ball decelerates at a constant rate .<br>
after that by simple physics background , you can solve this problem easily . <br>
<br>
Physics Abstract : <br>
* if you move by speed changed over time , then you have an acceleration 'a' .<br>
* In this case how to calculate speed 'v' , should you take max speed or min speed or what ?<br>
* note that speed decrease over time due to friction . 10 , 9 , 8 , ... , 0 .<br>
* so in this case you should take average speed = v(s) = ( v(start)-v(end) ) / 2 ;<br>
* also you should know that : if you move in a lines not parallel to horizontal or vertical and you want to <br>
calculate horizontal and vertical movement . how to calculate it ?<br>
* horizontal = d * cos (A) , vertical = d * sin(A) .<br>
* also note that you need to convert from degrees to radians to calculate sin and cosine function .<br> 
* to convert from degrees to radian you need to multiply * PI / 180 .<br>
* you can define PI 2*acos(0.0). <br>
by knowing these tricks , the problem 's going to be super easy :+1:  .<br>
<br>
**solution**
<br>
[https://github.com/mostafamt/Uva_Problems/blob/master/uva11130.cpp](https://github.com/mostafamt/Uva_Problems/blob/master/uva11130.cpp)
