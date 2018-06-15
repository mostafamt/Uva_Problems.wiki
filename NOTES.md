# Permutation and Combination , how to implement it ?
don't panic .
### Permutation : 
by easy , you can use c++ algorithm next permutation method . it's very good and sufficient .
### Combination :
you can use nested loop or use recursion . C(n,r) , if r is fixed in problem you can use loop . it's easier in this case.<br>
otherwise you can use recursion .<br>
for example : you want to generate all possible solution for C(5,3) <br>
![Permutation_and_combination](https://github.com/mostafamt/MyRepo/blob/master/permutation_and_combination.png)
<br><br>also , a third solution , you can use next_permutation then you can filter it ,but this solution is a bit slower.<br>

<br><br><br><br><br><br><br><br>
***




# Periods intersection , how to implement it ?
if you have two periods p1 = [2,5] and p2 = [4,10] and you want to find the intersection period .<br>
you can try this solution , may be not the best , but it works .... <br>
you can store the two periods in array and sort it from the begging and check if they intersect as follows .<br>
![intersected_periods](https://github.com/mostafamt/MyRepo/blob/master/intersected_periods.png)



***
