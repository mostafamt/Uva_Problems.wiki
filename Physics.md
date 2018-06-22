# Uva 11130 Billiard bounces
you should read this problem well to solve it . note that : <br>
1. a ball is launched from the middle of the table .<br>
2. the ball decelerates at a constant rate .<br>

after that by simple physics background , you can solve this problem easily . <br>

**Physics Abstract :** <br>
* if you move by speed changed over time , then you have an acceleration 'a' .<br>
* acceleration = speed / distance ,  a = s/d . <br>
* in the first sample input --> a = s / d = 10/10 = 1 inch/s --> a = -1 inch/second .<br>
* note that speed decrease over time due to friction "deceleration" . 10 , 9 , 8 , ... , 0 .<br>
* In this case how to calculate speed 'v' , should you take max speed or min speed or what ?<br>
* so in this case you should take average speed = v(s) = ( v(start)-v(end) ) / 2 ;<br>
* also you should know that : if you move in a lines not parallel to horizontal or vertical and you want to <br>
calculate horizontal and vertical movement . how to calculate it ?<br>
* horizontal = d * cos (A) , vertical = d * sin(A) .<br>
* d = v(avg) * s , v(avg) = v /2 . <br>
* horizontal = v * s * cos(A) / 2  ,  vertical = v * s * sin(A) / 2 . <br><br>  

**Notes:**
* also note that you need to convert from degrees to radians to calculate sin and cosine function .<br> 
* to convert from degrees to radians you need to multiply * PI / 180 .<br>
* you can define PI = 2*acos(0.0). <br><br>

by knowing these tricks , the problem 's going to be super easy :+1:  .<br>

**solution**<br>
[https://github.com/mostafamt/Uva_Problems/blob/master/uva11130.cpp](https://github.com/mostafamt/Uva_Problems/blob/master/uva11130.cpp)

***

