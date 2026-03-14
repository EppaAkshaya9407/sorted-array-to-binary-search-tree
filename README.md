# sorted-array-to-binary-search-tree
from typing import Optional, List
class TreeNode:
    def __init__(self, val=0, left=None, right=None):
        self.val = val
        self.left = left
        self.right = right
def BST(nums: List[int]) :
    if not nums:
        return None
    mid = len(nums) // 2
    root = TreeNode(nums[mid])
    root.left = BST(nums[:mid])
    root.right = BST(nums[mid+1:])
    return root
if __name__ == "__main__":
    nums = list(map(int, input("Enter sorted array elements :").split()))
    bst_root = BST(nums)
    stack = [bst_root]
    print("Preorder traversal of constructed BST:")
    while stack:
        node = stack.pop()
        if node:
            print(node.val, end=" ")
            stack.append(node.right)
            stack.append(node.left)
