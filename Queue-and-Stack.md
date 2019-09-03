- [Priority Queue](#priority-queue)
- [Using Queue for BFS](#using-queue-for-bfs)
- [Using Stack for DFS](#using-stack-for-dfs)
- [Stack/Queue Application](#stack-queue-application)
- [Monotone Stack](#monotone-stack)
- [Design Data Structure](#design-data-structure)
# Queue and Stack
## Priority Queue
[Introduction to Priority Queue](https://www.cnblogs.com/CarpenterLee/p/5488070.html)
## Using Queue for BFS
### Ex.200 Number of Islands
```
class Solution {
    public int numIslands(char[][] grid) {
        if(grid == null || grid.length == 0 ) return 0;
         int row = grid.length;
        int rowWidth = grid[0].length;
        Queue<Integer> queue = new LinkedList<>();
        int res = 0;
        for(int i=0; i < row; i++){
            for(int j=0; j < rowWidth; j++){
                if(grid[i][j] == '1'){
                    queue.add( rowWidth*i + j);
                    grid[i][j] = '0';
                    res ++;
                }
                while(!queue.isEmpty()){
                    int num = queue.remove();
                    int r = num / rowWidth;
                    int c = num % rowWidth;
                    if(r - 1 >= 0 && grid[r - 1][c] == '1'){
                        grid[r - 1][c] = '0';
                        queue.add((r - 1) * rowWidth + c);
                    }
                    if(r + 1 < row && grid[r+1][c] == '1'){
                        grid[r + 1][c] = '0';
                        queue.add((r + 1) * rowWidth + c);
                    }
                    if(c - 1 >= 0 && grid[r][c - 1] == '1'){
                        grid[r][c - 1] = '0';
                        queue.add(r * rowWidth + c - 1);
                    }
                    if(c + 1 < rowWidth && grid[r][c + 1] == '1'){
                        grid[r][c + 1] = '0';
                        queue.add(r * rowWidth + c + 1);
                    }
                }
            }
        }
        return res;
    }
}
```
### Ex.127 Word Ladder
```
class Solution {
    public int ladderLength(String beginWord, String endWord, List<String> wordList) {
        Set<String> dict = new HashSet<String>( wordList );
        if( dict.size() == 0 || !dict.contains( endWord ) ) return 0;
        Queue<String> queue = new LinkedList<>();
        int level = 2;
        queue.add( beginWord );
        dict.remove(beginWord);
        while( !queue.isEmpty() ){
            int size = queue.size();
            for( int j=0; j<size; j++ ){
                String word = queue.poll();
                for(int i = 0; i < word.length(); i++){
                    char[] words = word.toCharArray();
                    for(char c='a'; c<='z'; c++){
                        words[i] = c;
                        String newWord = new String(words);
                        if(newWord.equals( endWord )) return level ;
                        if(dict.remove( newWord )){
                            queue.add( newWord );
                        }
                    }
                }
            }
            level++;
            
        }
        return 0;
    }
}
```
## Using Stack for DFS
### Ex.200 Number of Islands
```
public int numIslands(char[][] grid) {
    int count=0;
    for(int i=0;i<grid.length;i++)
        for(int j=0;j<grid[0].length;j++){
            if(grid[i][j]=='1'){
                dfsFill(grid,i,j);
                count++;
            }
        }
    return count;
}
private void dfsFill(char[][] grid,int i, int j){
    if(i>=0 && j>=0 && i<grid.length && j<grid[0].length&&grid[i][j]=='1'){
        grid[i][j]='0';
        dfsFill(grid, i + 1, j);
        dfsFill(grid, i - 1, j);
        dfsFill(grid, i, j + 1);
        dfsFill(grid, i, j - 1);
    }
}
```
## Stack/Queue Application
## Monotone Stack
### Ex.456 132Patterns
Solution 1 (O(n ^ 2)):

Given s2, s1 should be the smallest possible value on its left ( s.t. s1 < s2), so that we spare most "space" for finding s3
```
class Solution {
    public boolean find132pattern(int[] nums) {
        if (nums.length < 3) return false;
        
        int[] s1Candidate = new int[nums.length];
        s1Candidate[0] = nums[0];
        for (int i = 1; i < nums.length; i++)
            s1Candidate[i] = Math.min(nums[i], s1Candidate[i-1]);
        
        for (int i = 0; i < nums.length; i++) {
            if (s1Candidate[i] == nums[i]) continue;
            for (int j = i + 1; j < nums.length; j++) {
                if (nums[j] < nums[i] && nums[j] > s1Candidate[i]) return true;
            }
        }
        return false;
    }
}
```
Given s2, s3 should be the largest possible value on its left (s.t. s3 < s2), so that we spare most "space" for finding s1.

Matain a monotone increasing stack for tracing s3.
Scan the array backward
```
class Solution {
    public boolean find132pattern(int[] nums) {
        if (nums.length < 3) return false;

        // s1 < s3 < s2
        int s3 = Integer.MIN_VALUE;
        Stack<Integer> stack = new Stack<>();
        for (int i = nums.length - 1; i >= 0; i--) {
            if (nums[i] < s3) return true;
            while (!stack.isEmpty() && nums[i] > stack.peek())
                s3 = stack.pop(); 
                // s3 is the largest one that is:
                // (1) on the right of i
                // (2) smaller than nums[i]
            stack.push(nums[i]);
        }
        return false;
    }
}
```
Solution3 👍 Using array to simulation stack and avoid extra space;
```
class Solution {
    public boolean find132pattern(int[] nums) {
        if(nums.length < 3) return false;
        int two = Integer.MIN_VALUE;
        int index = nums.length;
        
        for(int i = nums.length - 1; i >= 0 ;i--){
            if(nums[i] < two) return true;
            while(index < nums.length && nums[i] > nums[index]) two = nums[index++];
            nums[--index] = nums[i];
        }
        return false;
    }
}
```
## Design Data Structure