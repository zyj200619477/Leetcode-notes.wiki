- [Binary Tree Traversal](#binary-tree-traversal)
- [Solve Problems: Recursive approach / Iterative approach](#solve-problems--recursive-approach---iterative-approach)
- [From top-down to bottom-up](#from-top-down-to-bottom-up)
- [Others](#others)
# Binary Tree
## Binary Tree Traversal
## Solve Problems: Recursive approach / Iterative approach
/**
 * Definition for a binary tree node.
 * public class TreeNode {
 *     int val;
 *     TreeNode left;
 *     TreeNode right;
 *     TreeNode(int x) { val = x; }
 * }
 */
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
## From top-down to bottom-up
## Others