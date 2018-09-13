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

<br><br>
***
# Periods intersection , how to implement it ?
if you have two periods p1 = [2,5] and p2 = [4,10] and you want to find the intersection period .<br>
you can try this solution , may be not the best , but it works .... <br>
you can store the two periods in array and sort it from the begging and check if they intersect as follows .<br>
![intersected_periods](https://github.com/mostafamt/MyRepo/blob/master/intersected_periods.png)

***
<br><br>

# The Difference between TreeMap vs HashMap from one subtle aspect :
![map](https://www.differencebtw.com/wp-content/uploads/2016/10/hashmap-vs-treemap-1-810x405.jpg)<br>
<br>
suppose that you want to set Map key as a built-in class , and you need to use Map .<br>
if you are going to use Hash Map , you have to redefine equals and hash code in your built-in class .<br>
On the hand , if you are going to use Tree Map , you have to implement Comparable interface <br>
and define compareTo method .<br>
to improve your understanding , look at this problem [Uva 11286 - Conformity](https://uva.onlinejudge.org/index.php?option=com_onlinejudge&Itemid=8&category=24&page=show_problem&problem=2261)  <br>
now , think about jave solution . how to implement it ? <br>
also , compare between these two solution to understand what i mean :<br>
HashMap solution : [HashMap based solution](https://github.com/mostafamt/Uva_Problems/blob/master/Uva11286.java)<br>
TreeMap solution : [TreeMap based solution](https://github.com/AhmadElsagheer/UVa-Solutions/blob/master/v112/Conformity_UVa11286.java)
<br><br>
***
