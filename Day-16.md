# Restrictive Candy Crush

This article describes the question from Day 14 of the [30 Days of Code](https://practice.geeksforgeeks.org/courses/30-days-of-code) competition hosted by [Geeks for Geeks](https://www.geeksforgeeks.org/).

## Question

Given a string S and an integer K, the task is to reduce the string by applying the following operation:
Choose a group of K consecutive identical characters and remove them. The operation can be performed any number of times until it is no longer possible.

Example 1:

Input:
K = 2
S = "geeksforgeeks"
Output:
gksforgks
Explanation:
Modified String after each step: 
"geegsforgeeks" -> "gksforgks"

Example 2:

Input:
K = 2
S = "geegsforgeeeks" 
Output:
sforgeks
Explanation:
Modified String after each step:
"geegsforgeeeks" -> "ggsforgeks" -> "sforgeks"

Your Task:  
You don't need to read input or print anything. Complete the function Reduced_String() which takes integer K and string S as input parameters and returns the reduced string.

Expected Time Complexity: O(|S|)
Expected Auxiliary Space: O(|S|)

Constraints:
1 ≤ |S| ≤ 105
1 ≤ K ≤ |S|

## Solution

```Python
import re
class Solution:
    def Reduced_String(self, k, s):
        regex = '([a-z])'+'\\1'+'{'+"{}".format(k-1)+'}'
        for i in range(1,len(s)//2):
            r = re.sub(regex,"",s)
            if len(s) == len(r):
                break
            s = r
        return s
```