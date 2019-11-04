- [Binary Tree Traversal](#binary-tree-traversal)
- [Solve Problems: Recursive approach / Iterative approach](#solve-problems--recursive-approach---iterative-approach)
- [From top-down to bottom-up](#from-top-down-to-bottom-up)
- [Others](#others)
# Binary Tree
## Binary Tree Traversal
## Lc 397 Integer Replacement
```
class Solution {
    public int integerReplacement(int n) {
        int count = 0;
        while(n != 1){
            //if is even number
            if((n & 1) == 0){
                n = (n >>> 1);
            }else if(n == 3 || ((n >>> 1) & 1) == 0){
                n--;
            }else{
                n++;
            }
            count++;
        }
        return count;
    }
}
```
## From top-down to bottom-up
## Others