# Graph
## Ex210-Course Schedule

```
class Solution {
    public int[] findOrder(int numCourses, int[][] prerequisites) {
        List[] edges = new ArrayList[numCourses];
        int[] degree = new int[numCourses];
        for(int i = 0; i < numCourses; i++)
            edges[i] = new ArrayList<>();
        for(int[] pre : prerequisites){
            degree[pre[0]]++;
            edges[pre[1]].add(pre[0]);
        }
        Queue<Integer> queue = new LinkedList<>();
        for(int i = 0; i < numCourses; i++)
            if(degree[i] == 0)
                queue.offer(i);
        int count = 0;
        int[] res = new int[numCourses];
        while(!queue.isEmpty()){
            int cur = queue.poll();
            res[count++] = cur;
            //here should first get then transfer from object to int!!!!!
            for(int i = 0; i < edges[cur].size(); i++){
                int next = (int)edges[cur].get(i);
                degree[next]--;
                if(degree[next] == 0)
                    queue.offer(next);
            }
        }
        return count == numCourses ? res : new int[]{};
    }
}
```