# Check Tree Traversal

This article describes the question from Day 12 of the [30 Days of Code](https://practice.geeksforgeeks.org/courses/30-days-of-code) competition hosted by [Geeks for Geeks](https://www.geeksforgeeks.org/).

## Question

Given Preorder, Inorder and Postorder traversals of some tree of size N. The task is to check if they are all of the same tree or not.

Example 1:

Input:
N = 5
preorder[] = {1, 2, 4, 5, 3}
inorder[] = {4, 2, 5, 1, 3}
postorder[] = {4, 5, 2, 3, 1}
Output: Yes
Explanation: 
All of the above three traversals 
are of the same tree.
           1
         /   \
        2     3
      /   \
     4     5

Example 2:

Input:
N = 5
preorder[] = {1, 5, 4, 2, 3}
inorder[] = {4, 2, 5, 1, 3}
postorder[] = {4, 1, 2, 3, 5}
Output: No
Explanation: The three traversals can 
not be of the same tree.


Your Task:
You don't need to read input or print anything. Complete the function checktree() which takes the array preorder[ ], inorder[ ], postorder[ ] and integer N as input parameters and returns true if the three traversals are of the same tree or not. 

Expected Time Complexity: O(N2)
Expected Auxiliary Space: O(N)

Constraints:
1 ≤ N ≤ 103

## Solution

```Python
class Solution:
    def checktree(self, preorder, inorder, postorder, n): 
        if n == 0:
            return 1
        if n == 1:
            return preorder[0] == inorder[0] == postorder[0]
        if preorder[0] != postorder[n-1]:
            return 0
        idx = -1
        for i in range(n):
            if preorder[0] == inorder[i]:
                idx = i
                break
        if idx == -1:
            return 0
        left = self.checktree(preorder[1:], inorder, postorder, idx)
        right = self.checktree(preorder[idx + 1:], inorder[idx + 1:], postorder[idx:], n-idx-1)
        return left and right
```