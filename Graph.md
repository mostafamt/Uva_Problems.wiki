## Uva 12442
there is a trick . 
perform a special DFS . 
you must use a vector to store cycle vertices lengths , otherwise you getting TLE .<br>

## Uva 104
**Difficulty** : hard (challenge) <br>
**Tags** : _Dynamic Programming , Graph , Floyd-Warshal , complete Graph , stack_ . <br>

This problem is a varient of Floyd-Warshall 's algorithm .

Floyd-Warshall 's algorithm :
```c
for(int k = 0 ; k < n ; k++){
    for(int i = 0 ; i < n ; i++){
        for(int j = 0 ; j < n ; j++){
            int tmp = adjMat[i][k] + adjMat[k][j];
            if( tmp < adjMat[i][j] ){
                adjMat[i][j] = tmp ;
            }       
        }
    }
}
```

In this problem :
```c
for(int k = 0 ; k < n ; k++){
    for(int i = 0 ; i < n ; i++){
        for(int j = 0 ; j < n ; j++){
            int tmp = adjMat[i][k] * adjMat[k][j];
            if( tmp > adjMat[i][j] ){
                adjMat[i][j] = tmp ;
            }       
        }
    }
}
```
but you want to keep the number of transition :<br>
```cpp
for(int transition = 2 ; transition <= n ; transition++){
    for(int k = 0 ; k < n ; k++){
        for(int i = 0 ; i < n ; i++){
            for(int j = 0 ; j < n ; j++){
                int tmp = adjMat[transition-1][i][k] * adjMat[1][k][j];
                if( tmp > adjMat[transition][i][j] ){
                    adjMat[transition][i][j] = tmp ;
                }       
            }
        }
    }
}
```
also you want to keep the path , so you have to track it by this way :<br>
```cpp
for(int transition = 2 ; transition <= n ; transition++){
    for(int k = 0 ; k < n ; k++){
        for(int i = 0 ; i < n ; i++){
            for(int j = 0 ; j < n ; j++){
                int tmp = adjMat[transition-1][i][k] * adjMat[1][k][j];
                if( tmp > adjMat[transition][i][j] ){
                    adjMat[transition][i][j] = tmp ;
                    path[transition][i][j] = k ;
                }       
            }
        }
    }
}
```
to understand the path trick , consider the next figure :<br>

<p align="center">
<img src="https://github.com/mostafamt/Uva_Problems/blob/master/.screenshots/graph1.png" alt="alt text" width="550" height="100">
</p>


loop : 1 2 3 4 1 <br>
strat = 1 , end = 1 <br>
parent [ numberOfTransitions ] [ from ] [ to ] = intermediate vertex <br>
parent[4][1][1] = 4 <br>
parent[3][1][4] = 3 <br>
parent[2][1][3] = 2 <br>
parent[1][1][2] = 1 <br>
it gives : 1 4 3 2 1 <br>
you can use stack to inverse the sequence .<br><br>
My Implementation : [uva104](https://github.com/mostafamt/Uva_Problems/blob/084b2371d998f6d0dce7db83afe7cde0481f705e/uva104.cpp)<br>

also you can take a look to these resources :<br>
* http://www.algorithmist.com/index.php/UVa_104
* http://ruslanledesma.com/2016/05/26/arbitrage.html
* http://chchwy.blogspot.com/2008/12/acm-some-hint-about-uva-104.html
* https://abitofcs.blogspot.com/2014/08/a-bit-of-uva-uva-104-arbitrage.html
