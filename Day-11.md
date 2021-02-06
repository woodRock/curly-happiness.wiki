# Secret Cipher

This article describes the question from Day 11 of the [30 Days of Code](https://practice.geeksforgeeks.org/courses/30-days-of-code) competition hosted by [Geeks for Geeks](https://www.geeksforgeeks.org/).

## Solution

```Python
class Solution:
    def compress(self, s):
        n = len(s)
        v = [0]*n
        r = ''
        for i in range(1,n):
            j = v[i-1]
            while j > 0 and s[i] != s[j]:
                j = v[j-1]
            if s[i] == s[j]:
                j += 1
            v[i] = j
        i = n - 1
        while i >= 0:
            if i % 2:
                if v[i] >= (i+1)/2 and (i+1)%(2*(i+1-v[i])) == 0:
                    r += ('*')
                    i = i // 2
                    i += 1
                else:
                    r += s[i]
            else:
                r += s[i]
            i -= 1
        return r[::-1]
```