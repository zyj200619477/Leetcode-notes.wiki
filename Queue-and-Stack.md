- [Priority Queue](#priority-queue)
- [Using Queue for BFS](#using-queue-for-bfs)
- [Using Stack for DFS](#using-stack-for-dfs)
- [Stack/Queue Application](#stack-queue-application)
- [Monotone Stack](#monotone-stack)
- [Design Data Structure](#design-data-structure)
# Queue and Stack
## Priority Queue
[Introduction to Priority Queue](https://www.cnblogs.com/CarpenterLee/p/5488070.html)
### Ex.1057 Campus Bikes
Time complexity is O(M * N ) * log(M*N)
```
class Solution {
    public int[] assignBikes(int[][] workers, int[][] bikes) {
        PriorityQueue<int[]> queue = new PriorityQueue<>((a, b) -> {
            int comp = Integer.compare(a[0], b[0]);
            if(comp == 0){
                if(a[1] == b[1]){
                    return Integer.compare(a[2], b[2]);
                }
                return Integer.compare(a[1], b[1]);
            }
            return comp;
        });
        
        for(int i = 0; i < workers.length; i++){
            for(int j = 0; j < bikes.length; j++){
                int distance = Math.abs(workers[i][0] - bikes[j][0]) + Math.abs(workers[i][1] - bikes[j][1]);
                queue.offer(new int[] {distance, i, j});
            }
        }
        int[] result = new int[workers.length];
        Arrays.fill(result, -1);
        Set<Integer> bikeAssigned = new HashSet<>();
        
        while(bikeAssigned.size() < workers.length){
            int[] pairs = queue.poll();
            if(!bikeAssigned.contains(pairs[2]) && result[pairs[1]] == -1){
               bikeAssigned.add(pairs[2]);
               result[pairs[1]] = pairs[2]; 
            }
            
        }
        return result;
    }
}
```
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
### Ex.126 Word Ladder ii
错误： 没有把beginword加入到dictionary中，导致null pointer error
```
class Solution {
    public List<List<String>> findLadders(String beginWord, String endWord, List<String> wordList) {
        List<List<String>> res = new ArrayList<>();
        Set<String> dic = new HashSet<>(wordList);
        dic.add(beginWord);
        if(!dic.contains(endWord))  return res;
        
         Map<String, List<String>> map = new HashMap<>();
        Map<String, Integer> distance = new HashMap<>();
        List<String> path = new ArrayList<>();
          bfs(endWord, map, distance, dic);
        path.add(beginWord);
        dfs(res, path, beginWord, endWord, distance, map);
        return res;
    }
   private void bfs(String begin, Map<String, List<String>> map, Map<String, Integer> distance, Set<String> dict){
        Queue<String> queue = new LinkedList<>();
        queue.offer(begin);
        distance.put(begin, 0);
        for (String s : dict) {
            map.put(s, new ArrayList<String>());
        }
        while(!queue.isEmpty()){
            String cur = queue.poll();
            for(String next : expand(cur, dict)){
                map.get(next).add(cur);
                //if not visited
                if(!distance.containsKey(next)){
                    distance.put(next, distance.get(cur) + 1);
                    queue.offer(next);
                }
                
            }
        }
    }
    
  private void dfs(List<List<String>> ladders, List<String> path, String crt,
            String end, Map<String, Integer> distance,
            Map<String, List<String>> map) {
        
        if (crt.equals(end)) {
            ladders.add(new ArrayList<String>(path));
            return;
        } 
        for (String next : map.get(crt)) {
            if (distance.containsKey(next) && distance.get(crt) == distance.get(next) + 1) { 
                path.add(next);
                dfs(ladders, path, next, end, distance, map);
                path.remove(path.size() - 1);
            }
        }           
    }
    
     private List<String> expand(String crt, Set<String> dict) {
        List<String> expansion = new ArrayList<String>();

        for (int i = 0; i < crt.length(); i++) {
            for (char ch = 'a'; ch <= 'z'; ch++) {
                if (ch != crt.charAt(i)) {
                    String expanded = crt.substring(0, i) + ch
                            + crt.substring(i + 1);
                    if (dict.contains(expanded)) {
                        expansion.add(expanded);
                    }
                }
            }
        }

        return expansion;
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
### Ex.399 Evaluate Division
```
class Solution {
    public double[] calcEquation(List<List<String>> equations, double[] values, List<List<String>> queries) {
        Map<String, Map<String, Double>> map = new HashMap<>();
        for(int i = 0; i < equations.size(); i++){
            String first = equations.get(i).get(0);
            String second = equations.get(i).get(1);
            map.putIfAbsent(first, new HashMap<>());
            map.putIfAbsent(second, new HashMap<>());
            map.get(first).put(second, values[i]);
            map.get(second).put(first, 1 / values[i]);
        }
        
        double[] res = new double[queries.size()];
        for(int i = 0; i < queries.size(); i++){
            res[i] = dfs(map, queries.get(i).get(0), queries.get(i).get(1), 1.0, new HashSet<>());
        }
        return res;
    }
    private double dfs(Map<String, Map<String, Double>> map, String nominator, String denominator, double temp, Set<String> seen){
        if(!map.containsKey(nominator) || !seen.add(nominator)) return -1.0;
        if(nominator.equals(denominator)) return temp;
        Map<String, Double> nextQuery = map.get(nominator);
        for(String next : nextQuery.keySet()){
            double result = dfs(map, next, denominator, temp * nextQuery.get(next), seen);
            if(result != -1.0) return result;
        }
        return -1.0;
    }
}
```