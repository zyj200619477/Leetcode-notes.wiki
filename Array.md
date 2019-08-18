- [n-sum Problems](#n-sum-problems)
- [Two pointer method](#two-pointer-method)
  * [Ex.11 Container With Most Water](#ex11-container-with-most-water)
  * [Ex. 76 Minimum Window Substring](#ex-76-minimum-window-substring)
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
Ex.131 Palindrome Partitioning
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
# Binary Search

# Uncategorized

