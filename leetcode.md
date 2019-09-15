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
## 1+3+3²+3³+···+3^n次方
```
double powx(double x, int n) {
        if (n < 0) {
            if (x == 0) return 0;
            x = 1 / x;
            n = -n;
        }
        if (n == 0) return 1;
        double r = powx(x, n / 2);
        return (n & 1) == 1 ? x * r * r : r * r;
}

double powx1(double x, int n) {
        //当n是负数的情况
        if (n < 0) {
            if (x == 0) return 0;
            x = 1 / x;
            n = -n;
        }
        double ans = 1, tmp = x;
        while (n != 0) {
            if ((n&1)==1) {
                ans *= tmp;
            }
            n >>>= 1;
            tmp *= tmp;
        }
        return ans;
    }
```



