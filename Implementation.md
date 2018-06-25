# Uva 10137 The Trip
### Lessons learned 
1. Integer numbers more precise than floating point numbers .  
2. Use integer numbers as you can can especially in those problems that require more precision.

### Explanation 
I needed 3 submissions to pass this problem . you must be very precise with this problem .<br>
firstly , you should know that you are allowed in a range 1 cent = 1/100 dollar as a difference between<br>
each two members in the group .<br><br>
if you solved this problem straightforwardly , you will get WA verdict . **why ?** <br>
because this algorithm may not minimize the exchanged money.<br> 
also this algorithm will lose some cents as a precision error as you round floating point numbers .<br>
you haven't to lose any cents . you have to be precise and don't lose any cents .<br><br>
by all the way , it's better to use integer numbers rather than floating point numbers ,so we will use integer numbers .<br>
you can divide the total money to average and remainder . Average isn't the actual average .<br>
we can give who paid greater than average what he paid - average .<br>
by this you solved half of the problem . <br>
now we reach to the core problem , **how we should distribute remainder ?** <br>
you should minimize the exchanged money . who smallest than average should minimize its paid to who greater than <br>
average , so we can distribute remainder such that who greater than average can increase its paid by one <br>
cent to minimize the exchange money , but if the number of who greater than average smallest than remainder<br>
, we will choose `remainder - n` arbitrarly and increase its paid by one cent , where n : is the number<br>
who greater than average .<br>
reminder = sum % n . note that reminder can't exceed n-1 .<br><br> 
when i solved this problem , I had a bug like this : <br>
`double x = 278.78`<br>
`int y = x * 100 `<br>
this will out y = 27877 while i expect y = 27878 , so i changed my input style to `printf("%d.%d",&x,&y);`<br><br>
**solution:**<br>
[https://github.com/mostafamt/Uva_Problems/blob/master/uva10137.cpp](https://github.com/mostafamt/Uva_Problems/blob/master/uva10137.cpp)

