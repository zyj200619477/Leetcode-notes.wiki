- [n-sum Problems](#n-sum-problems)
- [Two pointer method](#two-pointer-method)
  * [Ex.11 Container With Most Water](#ex11-container-with-most-water)
  * [Ex. 76 Minimum Window Substring](#ex-76-minimum-window-substring)
- [Backtracking](#backtracking)
  * [Ex.39 Combination sum](#ex39-combination-sum)
  * [Ex.40 Combinations Sum II](#ex40-combinations-sum-ii)
  * [Ex.216 Combination Sum III](#ex216-combination-sum-iii)
  * [Ex.131 Palindrome Partitioning](#ex131-palindrome-partitioning)
  * [Ex.22 Generate Parentheses](#ex22-generate-parentheses)
  * [Ex.78 Subsets](#ex78-subsets)
  * [Ex.46 Permutations](#ex46-permutations)
  * [Ex.47 Permutations II](#ex47-permutations-ii)
- [Binary Search](#binary-search)
- [Uncategorized](#uncategorized)
# Arrays
# n-sum Problems
# next prev less element problem
## Ex. 84 Largest Rectangle in Histogram
1.Using array without stack
get prev less from begin, next less from end
```
class Solution {
    public int largestRectangleArea(int[] heights) {
        if (heights == null || heights.length == 0) return 0;
        int[] ple = new int[heights.length];
        int[] nle = new int[heights.length];
        Arrays.fill(ple,  -1);
        Arrays.fill(nle, heights.length);
        
        for(int i = 1; i < heights.length; i++){
            int j = i - 1;
            while(j >= 0 && heights[j] >= heights[i]){
                j = ple[j];
            }
            ple[i] = j;
        }
        
        for(int i = heights.length - 2; i >= 0; i--){
            int j = i + 1;
            while(j <= heights.length - 1 && heights[j] >= heights[i]){
                j = nle[j];
            }
            nle[i] = j;
        }
        int max =  0;
        for(int i = 0; i < heights.length; i++){
            max = Math.max(max, (nle[i] - ple[i] -  1) * heights[i]);
        }
        return max;
    }
}
```
solution2 using stack 
```
class Solution {
    public int largestRectangleArea(int[] heights) {
        if (heights == null || heights.length == 0) return 0;
        int[] ple = new int[heights.length];
        int[] nle = new int[heights.length];
        Arrays.fill(ple,  -1);
        Arrays.fill(nle, heights.length);
        Stack<Integer> snle = new Stack<>(), sple = new Stack<>();
        for(int i = 0; i < heights.length; i++){
            //错误总结是 heights[sple.peek() ]不是sple.peek()
            while(!sple.isEmpty() && heights[sple.peek()] >= heights[i]){
                sple.pop();
            }
            ple[i] = sple.isEmpty() ? -1 : sple.peek();
            sple.push(i);
            
            while(!snle.isEmpty() && heights[snle.peek()] > heights[i]){
                int k = snle.pop();
                nle[k] = i;
            }
            snle.push(i);
        }
        int max =  0;
        for(int i = 0; i < heights.length; i++){
            max = Math.max(max, (nle[i] - ple[i] -  1) * heights[i]);
        }
        return max;
    }
}
```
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
## Ex. 76 Minimum Window Substring
Sliding window method:

ATTENTION!!
Do not use "==" to compare two Integer objects. Use either a.equals(b) or a.intValue() == b.intValue().
```
class Solution {
    public String minWindow(String s, String t) {
        if(s.length() == 0 || t.length() == 0) return "";
        //use a map to store frequency of dic
        Map<Character,Integer> dicT = new HashMap<>();
        //use a map to keep track of frequency in slide window
        Map<Character,Integer> slideT = new HashMap<>();
        //formed to how many c is satisfied the frequency
        int formed = 0;
        int l=0, r=0;
        for(char c : t.toCharArray()){
            dicT.put(c, dicT.getOrDefault(c, 0) + 1);
        }
        int required = dicT.size();
        int[] ans = {-1, 0, 0};
        while(r < s.length()){
            char c = s.charAt(r);
            int count = slideT.getOrDefault(c, 0);
            slideT.put(c, count + 1);
            if(dicT.containsKey(c) && slideT.get(c).intValue() == dicT.get(c).intValue()){
                formed++;
            }
            while(l <= r && formed == required){
                char c2 = s.charAt(l);
                slideT.put(c2, slideT.get(c2) - 1);
                //update slideWindow length
                if(ans[0] == -1 || r - l + 1 < ans[0]){
                    ans[0] = r - l + 1;
                    ans[1] = l;
                    ans[2] = r;
                }
                if(dicT.containsKey(c2) && slideT.get(c2).intValue() < dicT.get(c2).intValue()){
                    formed--;
                }
                l++;
            }           
            r++;
        }
        return ans[0] == -1 ? "" : s.substring(ans[1], ans[2] + 1);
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
## Ex.216 Combination Sum III
```
class Solution {
    public List<List<Integer>> combinationSum3(int k, int n) {
        List<List<Integer>> res = new ArrayList<>();
        if(n == 0 || k == 0){
            return res;
        }
        List<Integer> list = new ArrayList<>();
        helper(1, res, list, n, k);
        return res;
    }
    private void helper(int index, List<List<Integer>> res, List<Integer> list, int target, int k){
        if (list.size() > k) {
            return;
        }
        if(list.size() == k && target == 0){
          res.add(new ArrayList<Integer>(list)); 
          return;
        }
        if (list.size() == k)  {
		return;
	    }
        for(int i = index; i <= 9; i++){
            if(i > target) break;
            list.add(i);
            helper(i + 1, res, list, target - i, k);
            list.remove(list.size() - 1);
        }
    }
}
```
Ex377 - Combination Sum IV
Solution: DP
Q: Why not backtracking?
A: Backtracking is applied only when we are asked to get all the valid instances. In Ex377 the goal is just to find "the NUMBER of possible combinations", without the need of knowing what are these combinations.

## Ex.131 Palindrome Partitioning
```
class Solution {
    public List<List<String>> partition(String s) {
        List<List<String>>  result = new ArrayList<>();
        List<String> list = new ArrayList<>();
        helper(s, 0, list, result);
        return  result;
    }
    private void helper(String s, int pos, List<String> list, List<List<String>> res){
        if(s.length() == pos) {
            res.add(new ArrayList<String>(list));
        }else{
            for(int i = pos; i < s.length(); i++){
                if(isPal(s, pos, i)){
                    list.add(s.substring(pos, i+1));
                    helper(s, i+1, list, res);
                    list.remove(list.size() - 1);
                }
            }
        }
    }
    private boolean isPal(String str, int start, int end){
        while(start < end) {
            if(str.charAt(start++) != str.charAt(end--)) return  false;    
        }
        return  true;
    }
}
```
## Ex.22 Generate Parentheses
```
class Solution {
    public List<String> generateParenthesis(int n) {
        List<String> res = new ArrayList<>();
        backtrack(res, "", 0, 0, n);
        return res;
    }
    private void backtrack(List<String> ans, String current, int open, int close, int max){
        if(current.length() == 2 * max) {
            ans.add(current);
            return;
        }
        if(open < max){
            backtrack(ans, current + "(", open + 1, close, max);
        }
        if(close < open){
            backtrack(ans, current + ")", open, close + 1, max);
        }
    }
}
```
## Ex.78 Subsets
```
class Solution {
    public List<List<Integer>> subsets(int[] nums) {
        List<List<Integer>> res = new ArrayList<>();
        if(nums.length == 0 || nums == null){
            return res;
        }
        List<Integer> list = new ArrayList<>();
        int index = 0;
        Arrays.sort(nums);
        helper(nums, 0, res, list);
        return res;
    }
    private void helper(int[] nums, int index, List<List<Integer>> res, List<Integer> list){
        res.add(new ArrayList<Integer>(list));
        for(int i = index; i < nums.length; i++){
            list.add(nums[i]);
            helper(nums, i + 1, res, list);
            list.remove(list.size() - 1);
        }
    }
}
```
Same for subsets II
skip duplicate elements
```
if(i != index && nums[i] == nums[i - 1]){
                continue;
            }
```
## Ex.77 Combinations
```
class Solution {
     public List<List<Integer>> combine(int n, int k) {
        List<List<Integer>> res = new ArrayList<>();
        if(n == 0 || k == 0){
            return res;
        }
        List<Integer> list = new ArrayList<>();
        int index = 0;
        helper(1, res, list, n, k);
        return res;
    }
    private void helper(int index, List<List<Integer>> res, List<Integer> list, int n, int k){
        if(list.size() == k){
          res.add(new ArrayList<Integer>(list));  
        }
        for(int i = index; i <= n; i++){
            list.add(i);
            helper(i + 1, res, list, n, k);
            list.remove(list.size() - 1);
        }
    }
}
```
## Ex.46 Permutations
区别是多用一个set控制下一个要取的数不重复，不需要startindex
```
class Solution {
    public List<List<Integer>> permute(int[] nums) {
        List<List<Integer>> res = new ArrayList<>();
        List<Integer> permutations = new ArrayList<>();
        Set<Integer> set = new HashSet<>();
        if(nums == null){
            return res;
        }
        if(nums.length == 0){
            res.add(permutations);
            return res;
        }
        helper(nums, res, permutations, set);
        return res;
    }
    private void helper(int[] nums, List<List<Integer>> res, List<Integer> permutations, Set<Integer> set){
        if(permutations.size() == nums.length){
            res.add(new ArrayList<Integer>(permutations));
            return;
        }
        for(int i = 0; i < nums.length; i++){
            if(set.contains(nums[i])){
                continue;
            }
            permutations.add(nums[i]);
            set.add(nums[i]);
            helper(nums, res, permutations, set);
            set.remove(nums[i]);
            permutations.remove(permutations.size() - 1);
        }
    }
}
```
## Ex.47 Permutations II
```
class Solution {
    public List<List<Integer>> permuteUnique(int[] nums) {
    List<List<Integer>> res = new ArrayList<>();
        List<Integer> permutations = new ArrayList<>();
        boolean[] used = new boolean[nums.length];
        if(nums == null){
            return res;
        }
        if(nums.length == 0){
            res.add(permutations);
            return res;
        }
        Arrays.sort(nums);
        helper(nums, res, permutations, used);
        return res;
    }
    private void helper(int[] nums, List<List<Integer>> res, List<Integer> permutations, boolean[] used){
        if(permutations.size() == nums.length){
            res.add(new ArrayList<Integer>(permutations));
            return;
        }
        for(int i = 0; i < nums.length; i++){
            if(used[i]){
                continue;//use used[] to avoid using same element
            }
         //If last element has been add to the list,we can continue add, or have to skip the duplicate one.
           if(i != 0 && nums[i] == nums[i - 1]  && !used[i - 1]) continue;
            permutations.add(nums[i]);
            used[i] =  true;  
            helper(nums, res, permutations, used);
            used[i] = false;
            permutations.remove(permutations.size() - 1);
        }
    }
}
```
# Binary Search
## Ex. 34 Find First and Last Position in Array
```
class Solution {
    public int[] searchRange(int[] nums, int target) {
        int low = 0, high = nums.length - 1;
        //base case
        if(nums.length == 0 || nums == null) return new int[]{-1, -1};
        while(low < high){
            int mid = low + (high - low) / 2;
            if(target > nums[mid]){
                low = mid + 1;
            }else{
                high = mid;
            }
        }
        int[] res = new int[2];
        if(nums[low] == target){
            res[0] = low;
        }else{
            res[0] = -1;
        }
        high = nums.length - 1;
        while(low < high){
            int mid = low + (high - low) / 2 + 1;
            if(target < nums[mid]){
                high = mid - 1;
            }else{
                low = mid;
            }
        }
        if(nums[high] == target){
            res[1] = high;
        }else{
            res[1] = -1;
        }
        return res;
    }
}
```
# Uncategorized
## 498 Diagonal Traverse
We need to keep the order.
```
class Solution {
    public int[] findDiagonalOrder(int[][] matrix) {
        if(matrix == null || matrix.length == 0 || matrix[0].length == 0) return new int[]{};
        int m = matrix.length;
        int n = matrix[0].length;
        int[][] dir = new int[][]{{-1, 1},{1, -1}};
        int d = 0;
        int[] res = new int[m * n];
        int row = 0, col = 0;
        for(int i = 0; i < m * n; i++){
            res[i] = matrix[row][col];
            row += dir[d][0];
            col += dir[d][1];
           
            if(col >=n){
                col = n-1;
                row = row + 2;
                d = 1-d;
            }
            if( row >= m){
                row = m-1;
                col = col + 2;
                d = 1-d;
            }
            if(row < 0){
                row = 0;
                d = 1-d;
            }
            if(col < 0){
                col = 0;
                d = 1-d;
            }
        }
        return res;
    }
}
```

