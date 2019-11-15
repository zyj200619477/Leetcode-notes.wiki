- [Binary Tree Traversal](#binary-tree-traversal)
- [Solve Problems: Recursive approach / Iterative approach](#solve-problems--recursive-approach---iterative-approach)
- [From top-down to bottom-up](#from-top-down-to-bottom-up)
- [Others](#others)
# Binary Tree
## Binary Tree Traversal
## Solve Problems: Recursive approach / Iterative approach
```
class Solution {
    public int countNodes(TreeNode root) {
        if(root == null) return 0;
        if(root.left == null) return 1;
        int height = 0;
        int nodeSum = 0;
        TreeNode cur = root;
        while(cur.left != null){
            cur= cur.left;
            nodeSum += (1 << height);
            height++;
            
        }
        return nodeSum + countLastLevel(root, height);
    }
    private int countLastLevel(TreeNode root, int height){
        if(height == 1){
            if(root.right != null) return 2;
            else if (root.left != null) return 1;
            else return 0;
        }
        TreeNode midNode = root.left;
        int currentHeight = 1;
        while(currentHeight < height){
            midNode = midNode.right;
            currentHeight ++;
        }
        if(midNode == null) return countLastLevel(root.left, height - 1);
        else return (1 << (height - 1)) + countLastLevel(root.right, height - 1);
    }
}
```
437. Path Sum III
```
class Solution {
    public int pathSum(TreeNode root, int sum) {
        Map<Integer, Integer> map = new HashMap<>();
        map.put(0, 1);
        return getPathSum(map, root, 0, sum);
    }
    private int getPathSum(Map<Integer, Integer> map, TreeNode cur, int sum, int target){
        if(cur == null) return 0;
        sum += cur.val;
        int pathToCur = map.getOrDefault(sum - target, 0);
        map.put(sum, map.getOrDefault(sum, 0) + 1);
        int res = pathToCur + getPathSum(map, cur.left, sum, target) + getPathSum(map, cur.right, sum, target);
        //do backtracking
        map.put(sum, map.get(sum) - 1);
        return res;
    }
}
```
## From top-down to bottom-up
## Others