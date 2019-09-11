#Ex.Split Array Largest Sum
```
class Solution {
    public int splitArray(int[] nums, int m) {
        long sum = 0, max = 0;
        for(int num : nums){
            max= Math.max(max, num);
            sum += num;
        }
        long l = max, r = sum;
        while(l < r){
            long mid = l + (r - l) / 2;
            if(isNoMoreThenM(nums, mid, m)){
                r = mid ;
            }else{
                l = mid + 1;
            }
        }
        return (int)r;
    }
    private boolean isNoMoreThenM(int[] nums, long target, int m){
        int sum = 0;
        int count = 1;
        for(int num : nums){
            sum += num;
            if(sum > target){
                sum = num;
                count++;
                if(count > m){
                    return false;
                }
            }
        }
        return  true;
    }
}
```