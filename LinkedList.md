- [Recursive v.s. Iterative](#recursive-vs-iterative)
- [Two pointer method](#two-pointer-method)
- [LRU & LFU](#lru---lfu)
# LinkedList
## Recursive v.s. Iterative
## Two pointer method
## LRU & LFU
## EX.234  Palindrome Linked List
Solution 1:
recursive
```
class Solution {
    ListNode left;
    public boolean isPalindrome(ListNode head) {
        left = head;
        return isListPalindrome(head);
    }
    private boolean isListPalindrome(ListNode right){
        if(right == null){
            return true;
        }
        boolean isList = isListPalindrome(right.next);
        if(!isList) return false;
        boolean l2 = left.val == right.val;
        this.left = left.next;
        return l2;
    }
}
```
Solution2: reverse second part:
```
class Solution {
    public boolean isPalindrome(ListNode head) {
        if(head==null || head.next==null) return true;
        ListNode fast=head;
        ListNode slow=head;
        while(fast!=null && fast.next!=null){
        slow=slow.next;
        fast=fast.next.next;
        }
        if(fast!=null){
            slow=slow.next;
        }
        slow=reverse(slow);
        fast=head;
        while(slow!=null){
            if(slow.val==fast.val){
                slow=slow.next;
                fast=fast.next;
            }else{
                return false;
            }
        }
        return true;
        
    }
    private ListNode reverse(ListNode head){
        ListNode prev=null;
        ListNode curr=head;
        while(curr!=null){
            ListNode next=curr.next;
            curr.next=prev;
            prev=curr;
            curr=next;
        }
        return prev;
    }
}
```