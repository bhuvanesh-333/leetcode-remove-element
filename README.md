# LeetCode 27: Remove Element

## Problem Description

Given an integer array `nums` and an integer `val`, remove all occurrences of `val` in `nums` **in-place**. The order of the elements may be changed. Return the number of elements in `nums` which are not equal to `val`.

**Problem Link:** [LeetCode #27 - Remove Element](https://leetcode.com/problems/remove-element/)

## Solution Approach

### Two-Pointer Technique
- Use a pointer `a` to track the position for non-val elements
- Iterate through array with index `i`
- When element ≠ val, copy to position `a` and increment `a`
- Return `a` as count of valid elements

### Complexity Analysis
- **Time Complexity:** O(n) - Single pass through array
- **Space Complexity:** O(1) - In-place modification

## Code

class Solution {
public int removeElement(int[] nums, int val) {
int a = 0;

text
    for (int i = 0; i < nums.length; i++) {
        if (nums[i] != val) {
            nums[a] = nums[i];
            a++;
        }
    }

    return a;
}
}

text

## Examples

### Example 1:
Input: nums =, val = 3
​
Output: 2, nums = [2,2,,]
Explanation: First two elements are 2, count = 2

text

### Example 2:
Input: nums =, val = 2
​
Output: 5, nums = [0,1,4,0,3,,,_]
Explanation: Five elements remain: 0, 1, 4, 0, 3

text

## How It Works

1. Initialize pointer `a = 0` for next valid position
2. Loop through array with `i`
3. If `nums[i] ≠ val`:
   - Copy `nums[i]` to `nums[a]`
   - Increment `a`
4. Return `a` (count of non-val elements)

## Constraints
- `0 <= nums.length <= 100`
- `0 <= nums[i] <= 50`
- `0 <= val <= 100`

## Tags
`Array` `Two Pointers` `In-place Algorithm` `Easy`

## Author
[Your Name](https://github.com/yourusername)

---
**Difficulty:** Easy  
**Language:** Java  
**Status:** ✅ Accepted
