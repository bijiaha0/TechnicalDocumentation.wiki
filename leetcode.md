最优化，问方法数的问题：1、dp   2、dfs   3、数学方法。

## 手写二分查找
```
    public int search(int[] nums, int target) {
        int n = nums.length;
        return dfs(nums,0,n-1,target);
    }
    int dfs(int[] nums,int left,int right,int target){
        if(left > right) return -1;
        int mid = left+(right-left)/2;
        if(nums[mid]==target) {return mid;
        } else if(nums[mid]>target){
            return dfs(nums,left,mid-1,target);
        }else{
            return dfs(nums,mid+1,right,target);
        }
    }
```
## 1+3+3²+3³+···+3n次方
```

```



