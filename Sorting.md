- [Basis](#basis)
  * [Selection sort and insertion sort](#selection-sort-and-insertion-sort)
  * [Merge sort](#merge-sort)
  * [Quick Sort](#quick-sort)
  * [Bucket Sort](#bucket-sort)
  * [Ex147 - Insertion Sort List](#ex147---insertion-sort-list)
  * [Ex148 - Sort List](#ex148---sort-list)
- [Application](#application)
- [Processing based on sorted array/matrix](#processing-based-on-sorted-array-matrix)
# Sorting
## Basis
### Selection sort and insertion sort
![](https://github.com/SaoYan/LeetCodeNotes/wiki/assets/sorting_summary.png)
### Merge sort
### Kth Largest(Smallest) Element in an Array
Solution 1 QuickSelect
```
class Solution {
    public int findKthLargest(int[] nums, int k) {
        if(nums.length ==0 || nums == null){
            return  Integer.MAX_VALUE;
        }
        return findKthSmallest(nums, 0, nums.length - 1, nums.length - k);
    }
    private int findKthSmallest(int[] nums, int start, int end, int k){
        if (start > end)return Integer.MAX_VALUE;
        if (start == end){
            if(start == k) return nums[k];
            return Integer.MAX_VALUE;
        }
        int left = start;
        Random random = new Random();
        int pivot = start + random.nextInt(end - start );
        Swap(nums, pivot, end);
        for(int i = start; i <= end - 1; i++){
            if(nums[i] < nums[end]){
                Swap(nums, left++, i);
            }
        }
        Swap(nums, left, end);
        if(left == k){
            return nums[k];
        }else if(left < k){
            return findKthSmallest(nums, left + 1, end, k);
        }else{
            return findKthSmallest(nums, start, left - 1, k);
        }
        
    }
    
    private void Swap(int[] A, int a, int  b){
        int temp =  A[a];
        A[a] = A[b];
        A[b] = temp;
    }
}
```
Solution2 minHeap
Time: O(k) + O((n-k) * logk) | Space: O(K)
```
class Solution {
    public int findKthLargest(int[] nums, int k) {
        PriorityQueue<Integer> heap = new PriorityQueue<>((n1, n2) -> n1 - n2);
        for(int n : nums){
            heap.add(n);
            if(heap.size()  > k){
                heap.poll();
            }
        }
        return heap.poll();
    }
}
```
Solution3 maxHeap

如果考虑k无限接近n
Max: O(n + nlog(n)) ~= O(nlogn)
Min: O(n + logk) ~= O(n)

如果考虑k = 0.5n
Max: O(n + nlogn)
Min: O(n + nlogn)

如果考虑n 无限大
Max: O(constant * n) 为什么是constant * n，参考
Min: O(log(k) * n)
Time: O(n) + O(k)*log(n) | Space: O(n)
### Quick Sort



public void quickSort(int[] A, int start, int end) {
        if (start >= end) {
            return;
        }

        int index = rand.nextInt(end - start + 1)  + start;
        int pivot = A[index];
        int left = start;
        int right = end;
        
        while (left <= right) {
            while (left <= right && A[left] < pivot) {
                left ++;
            }
            while (left <= right && A[right] > pivot) {
                right --;
            }
            
            if (left <= right) {
                int temp = A[left];
                A[left] = A[right];
                A[right] = temp;
                
                left ++;
                right --;
            }
        }
        // A[start... right] 
        quickSort(A, start, right);
        // A[left ... end]
        quickSort(A, left, end);
    }
### Bucket Sort
### Ex147 - Insertion Sort List
### Ex148 - Sort List
## Application
## Processing based on sorted array/matrix