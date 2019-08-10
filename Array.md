- [n-sum Problems](#n-sum-problems)
- [Two pointer method](#two-pointer-method)
  * [Ex.11 Container With Most Water](#ex11-container-with-most-water)
- [Backtracking](#backtracking)
- [Binary Search](#binary-search)
- [Uncategorized](#uncategorized)
# Arrays
# n-sum Problems

# Two pointer method
## Ex.11 Container With Most Water
```
class Solution {
    public int maxArea(int[] height) {
        int max = 0;
        int left = 0;
        int right = height.length-1;
        while(left < right){
            int ht = Math.min( height[left], height[right]);
            max = Math.max(max, (right-left)*ht);
            if(height[left] <= height[right]){
                left ++;
            }else{
                right --;
            }  
        }
        return max;
    }
}
```
# Backtracking

# Binary Search

# Uncategorized

