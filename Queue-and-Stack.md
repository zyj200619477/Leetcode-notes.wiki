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
## Design Data Structure