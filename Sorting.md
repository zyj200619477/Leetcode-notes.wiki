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