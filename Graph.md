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
## Ex802-Final Eventual Safe States
```
class Solution {
    enum State{
        SAFE,
        UNSAFE
    }
    public List<Integer> eventualSafeNodes(int[][] graph) {
        if(graph == null || graph.length == 0) return new ArrayList<>();
        int len = graph.length;
        State[] state = new State[len];
        List<Integer> res = new ArrayList<>();
        for(int i = 0; i < len; i++){
            if(isSafe(graph, i, state))
                res.add(i);
        }
        return res;
    }
    private boolean isSafe(int[][] graph, int node, State[] state){
        if(state[node] != null)
            return state[node] == State.SAFE;
        state[node] = State.UNSAFE;
        for(int next : graph[node]){
            if(!isSafe(graph, next, state)) return false;
        }
        state[node] = State.SAFE;
        return true;
    }
}
```