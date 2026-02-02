# [4. Median of Two Sorted Arrays](https://leetcode.com/problems/median-of-two-sorted-arrays/)

## 📝 Description

Given two sorted arrays `nums1` and `nums2` of size `n` and `m` respectively, return the **median** of the two sorted arrays.

### Examples

**Example 1:**
- **Input:** `nums1 = [1,3]`, `nums2 = [2]`
- **Output:** `2.00000`
- **Explanation:** Merged array = `[1,2,3]` and median is `2`.

**Example 2:**
- **Input:** `nums1 = [1,2]`, `nums2 = [3,4]`
- **Output:** `2.50000`
- **Explanation:** Merged array = `[1,2,3,4]` and median is `(2 + 3) / 2 = 2.5`.

---

## 💡 Intuition & Approach

The provided solution follows a **Merge and Sort** strategy:

1. **Combine Arrays:** Create a new array `c` with a size equal to the sum of both input arrays (`n + m`).
2. **Transfer Data:** Copy all elements from `nums1` and `nums2` into array `c`.
3. **Sort:** Use `Arrays.sort(c)` to ensure the combined array is in ascending order.
4. **Calculate Median:**
   - If the total length is **odd**, the median is the middle element.
   - If the total length is **even**, the median is the average of the two middle elements.

## 🚀 Complexity Analysis

- **Time Complexity:** $O((n+m) \log(n+m))$ — Dominating factor is the sorting step on the combined array.
- **Space Complexity:** $O(n+m)$ — A new array `c` is created to store all elements.

---

## 🛠️ Implementation (Java)

```java
class Solution {
    public double findMedianSortedArrays(int[] nums1, int[] nums2) {
        int n = nums1.length;
        int m = nums2.length;
        int c[] = new int[n+m];
        double median;
        int f, g;

        for(int i=0; i<n; i++) {
            c[i] = nums1[i];
        }
        for(int j=0; j<m; j++) {
            c[n+j] = nums2[j];
        }
        
        java.util.Arrays.sort(c);
        
        if((n+m)%2 != 0) {
            median = c[(n+m)/2];
        } else {
            f = c[(n+m)/2];
            g = c[(n+m)/2-1];
            median = (f+g)/2.0;
        }
        return median;
    }
}
