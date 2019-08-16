- [n-sum Problems](#n-sum-problems)
- [Two pointer method](#two-pointer-method)
  * [Ex.11 Container With Most Water](#ex11-container-with-most-water)
- [Backtracking](#backtracking)
  * [Ex.39 Combination sum](#ex39-combination-sum)
  * [Ex.40 Combinations sum II](#ex40-combinations-sum-ii)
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
## Ex.39 Combination sum
```
class Solution {
    public List<List<Integer>> combinationSum(int[] candidates, int target) {
        List<List<Integer>> results = new ArrayList<>();
        
        if(candidates == null) return results;
        
        Arrays.sort(candidates);
        List<Integer> combination = new ArrayList<>();
        
        //把所有以[]开头的和为targetde组合放到results里
        recursion(candidates, 0, target, combination, results);
        
        return results;
    }
    private void recursion(int[] candidates, int startIndex, int remainTarget, List<Integer> combination, List<List<Integer>> results){
        //3.递归出口
        if(remainTarget == 0){
            results.add(new ArrayList<Integer>(combination));
            return;
        }
        
        //2.递归拆解
        for(int i = startIndex; i < candidates.length; i++){
            if(remainTarget < candidates[i]){
                break;
            }
            
            if(i != 0 && candidates[i] == candidates[i - 1]){
                continue;
            }
            
            combination.add(candidates[i]); //[1,2] -[1,2,3]
            recursion(candidates, i, remainTarget - candidates[i], combination, results); //choose same number unlimted times.
            combination.remove(combination.size() - 1); // [1,2,3]->[1,2]
        }
    }
}
```
## Ex.40 Combinations Sum II
```
class Solution {
    public List<List<Integer>> combinationSum2(int[] candidates, int target) {
         List<List<Integer>> results = new ArrayList<>();
        
        if(candidates == null) return results;
        
        Arrays.sort(candidates);
        List<Integer> combination = new ArrayList<>();
        //把所有以[]开头的和为targetde组合放到results里
        recursion(candidates, 0, target, combination, results);
        
        return results;
    }
    private void recursion(int[] candidates, int startIndex, int remainTarget, List<Integer> combination, List<List<Integer>> results){
        //3.递归出口
        if(remainTarget == 0){
            results.add(new ArrayList<Integer>(combination));
            return;
        }
        
        //2.递归拆解
        for(int i = startIndex; i < candidates.length; i++){
            if(remainTarget < candidates[i]){
                break;
            }
            //for each level, can't add same element, but for startindex, it cannot be escaped.
            if(i != startIndex && candidates[i] == candidates[i - 1]){
                continue;
            }
          
            combination.add(candidates[i]); //[1,2] -[1,2,3]
            //avoid using same element
            recursion(candidates, i + 1, remainTarget - candidates[i], combination, results); 
            combination.remove(combination.size() - 1); // [1,2,3]->[1,2]
        }  
    }
}
```
# Binary Search

# Uncategorized

