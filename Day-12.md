# Bit Difference

This article describes the question from Day 12 of the [30 Days of Code](https://practice.geeksforgeeks.org/courses/30-days-of-code) competition hosted by [Geeks for Geeks](https://www.geeksforgeeks.org/).

## Solution

```Python
class Solution:
    def sumBitDiff(self, arr, n): 
        s, c1, c2 = 0,0,0
        for i in range(32):
            c1, c2 = 0,0
            for j in range(n):
                if arr[j] & 1 << i >= 1:
                    c1 += 1
                else:
                    c2 += 1
            s += 2 * c1 * c2
        return s
```