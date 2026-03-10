# Array-10-gg
Practice program
class Solution:
    def findFloor(self, arr, x):
        left = 0
        right = len(arr) - 1
        ans = -1

        while left <= right:
            mid = (left + right) // 2

            if arr[mid] <= x:
                ans = mid
                left = mid + 1
            else:
                right = mid - 1

        return ans
  Output:
  Input: 
arr[] =
1 2 8 10 10 12 19
x =
5
Your Output:
1
Expected Output:
1
