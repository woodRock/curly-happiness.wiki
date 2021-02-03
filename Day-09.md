```
class Solution:
    def transfigure(self, a, b): 
        if (len(a) != len(b)):
            return -1
        i,j,s = 0,0,0
        c = [0] * 256
        for i in range(len(a)):
            c[ord(a[i])] += 1
            c[ord(b[i])] -= 1
        for i in range(256):
            if c[i] != 0:
                return -1
        i = len(a) - 1
        j = len(b) - 1
        while i >= 0:
            if a[i] != b[j]:
                s += 1
            else:
                j -= 1
            i -= 1
        return s
```