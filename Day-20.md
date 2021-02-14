# Valentine Sum

This article describes the question from Day 20 of the [30 Days of Code](https://practice.geeksforgeeks.org/courses/30-days-of-code) competition hosted by [Geeks for Geeks](https://www.geeksforgeeks.org/).

## Question 

Cupid wants to strike maximum houses in Geek Land on Valentine's Day. The houses in Geek Land are arranged in the form of a binary tree. Cupid is standing at target node initially. 
Find the sum of all nodes within a maximum distance k from target node. The target node should be included in the sum.


Example 1:

Input:
                   1
                 /    \
                2      9
               /      /  \
              4      5     7
            /   \         /  \
           8     19     20    11
          /     /  \
         30   40   50
target = 9, K = 1
Output:
22
Explanation:
Nodes within distance 1 from 9 are 9, 5, 7, 1  

Example 2:

Input:
                   1
                 /    \
                2      9
               /      /  \
              4      5     7
            /   \         /  \
           8     19     20    11
          /     /  \
         30   40   50
target = 40, K = 2
Output:
113
Explanation:
Nodes within distance 2 from 40 are 40, 19, 50, 4


Your Task:
You don't need to read input or print anything. Complete the function sum_at_distK() which takes the root of the tree, target, and K  as input parameter and returns the sum of all nodes within a max distance of k from the target


Expected Time Complexity: O(N)
Expected Auxiliary Space: O(N)


Constraints:
1 ≤ N, Node Value ≤ 105
1 ≤ K ≤ 20

## Solution

```Python
class Solution:
    def storeparent(self, root, target):
        t = root
        um = {}
        if root == None:
            return False
        um[root] = None
        q = [] 
        q.append(root)
        while len(q) > 0:
            p = q.pop()
            if p.data == target:
                t = p
            if p.left != None:
                um[p.left] = p
                q.append(p.left)
            if p.right != None:
                um[p.right] = p
                q.append(p.right)
        return t,um
        
    def sum_at_distK(self, root, target, k): 
        t,um = self.storeparent(root,target)
        if t == None:
            return 0;
        c = 0
        q = []
        s = set()
        q.append(t)
        s.add(t)
        l = 0
        while len(q) > 0 and l <= k:
            for i in range(len(q)):
                f = q.pop(0)
                c += f.data
                if f.right and f.right not in s:
                    q.append(f.right)
                    s.add(f.right)
                if f.left and f.left not in s:
                    q.append(f.left)
                    s.add(f.left)
                if um[f] and um[f] not in s:
                    q.append(um[f])
                    s.add(um[f])
            l += 1
        return c
```

## References

- [credit](https://www.youtube.com/watch?v=6N7y7EFeuhI&feature=emb_title)