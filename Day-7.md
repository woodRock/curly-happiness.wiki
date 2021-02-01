# Day 7

## Question

Given an array of size N, find the number of distinct pairs {a[i], a[j]} (i != j) in the array with their sum greater than 0.

Example 1:

Input: N = 3, a[] = {3, -2, 1} Output: 2 Explanation: {3, -2}, {3, 1} are two possible pairs.

Example 2:

Input: N = 4, a[] = {-1, -1, -1, 0} Output: 0 Explanation: There are no possible pairs.

Your Task:
You don't need to read input or print anything. Complete the function ValidPair() which takes the array a[ ] and size of array N as input parameters and returns the count of such pairs.

Expected Time Complexity: O(N * Log(N)) Expected Auxiliary Space: O(1)

Constraints: 1 ≤ N ≤ 105 -104 ≤ a[i] ≤ 104

## Simple Solution

A naive approach to this question would be to generate all the possible pairs, then filter it for those whose sums are greater than zero. However, this does not fit the time complexity of the problem. For simplicity, we can employ the `combinations` method from the `itertools` library. This generates all possible combinations from a list, in our case pairs (n=2).

```python
from itertools import combinations 
class Solution:
    def ValidPair(self, a, n): 
    	pairs = combinations(a,2)
        sums = map(sum, pairs)
        valid = list(filter(lambda x: sum(x) > 0, sums))
        return max(valid)
```

Instead, we need to generate an answer that works in one pass `O(N * Log(N))`. So we must optimize our solution.

## Code

Here we have an approach that completes its execution within the time constraints.

```Python
class Solution:
    def ValidPair(self, a, n): 
    	p = 0 
    	q = len(a) - 1
    	s = 0
    	a.sort()
    	while p<q:
	        if (a[p]+a[q]>0):
    	        s += q-p
    	        q -= 1
    	    else:
    	        p += 1
        return s
```

This solution starts by sorting the array. This is so the smallest numbers come first. We check if the first `p` and last `q` numbers of the sorted array make a pair whose sum is greater than zero. If they do, then all the proceeding pairs, i.e., (_a_,_q_-1), (_a_,_q_-2), etc ..., must also be valid, since `q` is the largest. In this scenario, we add `q-p` to our sum and decrease `q` by one. In the scenario that `p+q` is not greater than zero, we increase `p` by one and perform the same operation again.