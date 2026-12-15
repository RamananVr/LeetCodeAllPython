---
comments: true
difficulty: Hard
rating: 2118
source: Biweekly Contest 197 Q4
---

<!-- problem:start -->

# [4133. Longest Mirror Subsequence](https://leetcode.com/problems/longest-mirror-subsequence)

## Description

<!-- description:start -->

<p>You are given an integer array <code>nums</code>.</p>

<p>A <strong>non-empty</strong> <strong><span data-keyword="subsequence-array">subsequence</span> </strong>is called a <strong>mirror subsequence</strong> if the sum of its <strong>first half</strong> is equal to the sum of its <strong>second half</strong>.</p>

<p>For subsequences of <strong>odd</strong> length, the <strong>middle</strong> element is ignored when comparing the two halves. In particular, a subsequence of length 1 is always a mirror subsequence.</p>

<p>Return an integer denoting the <strong>length</strong> of the <strong>longest mirror subsequence</strong> in <code>nums</code>.</p>

<p>&nbsp;</p>
<p><strong class="example">Example 1:</strong></p>

<div class="example-block">
<p><strong>Input:</strong> <span class="example-io">nums = [4,-5,9,2,3,-4]</span></p>

<p><strong>Output:</strong> <span class="example-io">5</span></p>

<p><strong>Explanation:</strong></p>

<ul>
	<li>One longest mirror subsequence is <code>[4, -5, 9, 3, -4]</code>.</li>
	<li>Its first half is <code>[4, -5]</code>, with sum <code>4 + (-5) = -1</code>.</li>
	<li>The middle element 9 is ignored.</li>
	<li>Its second half is <code>[3, -4]</code>, with sum <code>3 + (-4) = -1</code>.</li>
	<li>Thus, this subsequence is a mirror subsequence of length 5.</li>
</ul>
</div>

<p><strong class="example">Example 2:</strong></p>

<div class="example-block">
<p><strong>Input:</strong> <span class="example-io">nums = [1,2,1,2]</span></p>

<p><strong>Output:</strong> <span class="example-io">4</span></p>

<p><strong>Explanation:</strong></p>

<ul>
	<li>The entire array is a mirror subsequence.</li>
	<li>Its first half is <code>[1, 2]</code>, with sum <code>1 + 2 = 3</code>.</li>
	<li>Its second half is <code>[1, 2]</code>, with sum <code>1 + 2 = 3</code>.</li>
	<li>Since both sums are equal, the answer is 4.</li>
</ul>
</div>

<p><strong class="example">Example 3:</strong></p>

<div class="example-block">
<p><strong>Input:</strong> <span class="example-io">nums = [1,2,3]</span></p>

<p><strong>Output:</strong> <span class="example-io">1</span></p>

<p><strong>Explanation:</strong></p>

<p>There is no mirror subsequence of length 2 or 3, so the answer is 1.</p>
</div>

<p>&nbsp;</p>
<p><strong>Constraints:</strong></p>

<ul>
	<li><code>1 &lt;= nums.length &lt;= 50</code></li>
	<li><code>-20 &lt;= nums[i] &lt;= 20</code></li>
</ul>

<!-- description:end -->

## Solutions

<!-- solution:start -->

### Solution 1: Dynamic Programming

<!-- thinking:start -->

> **Thinking**
>
> $n$ reaches $50$, so enumerating subsequences is $2^{n}$ and does not fit. A mirror only requires the sum of the first half to equal the sum of the second half. The middle element of an odd-length subsequence is ignored, and a subsequence of length $1$ has difference $0$.
>
> The objective is the length, and the constraint is the difference of the two half sums. Only difference $0$ is a mirror, so the state has to keep that difference.
>
> Use interval DP on the subarray $\textit{nums}[i..j]$. The state is the longest subsequence in that subarray whose half-sum difference is $d$. Values lie between the minimum and the maximum, and one half has at most $\lfloor\textit{len}/2\rfloor$ elements, so $|d|$ is at most $\lfloor\textit{len}/2\rfloor\cdot v$, where $v$ is the difference between the maximum and the minimum. An offset $m$ moves a possibly negative difference into the middle of the index range.
>
> Dropping the left or the right endpoint leaves the difference unchanged and reads the answer from the interval that is one cell shorter. Taking both endpoints adds $\textit{nums}[i]-\textit{nums}[j]$ to the inner difference and adds $2$ to the length. Taking only those two endpoints gives length $2$. Intervals are rolled forward by length. The previous layer and the one before it are the intervals missing one endpoint and two endpoints. The length on the whole array with difference $0$ is the answer.

<!-- thinking:end -->

Let $v=\max(\textit{nums})-\min(\textit{nums})$ and $m=\lfloor n/2\rfloor\cdot v$. The half-sum difference is stored at index $k$, and the actual difference is $k-m$.

$f(\textit{len},i,k)$ is the longest subsequence of $\textit{nums}[i..i+\textit{len}-1]$ whose half-sum difference has index $k$. When $\textit{len}=1$, every start has length $1$ at difference $0$.

$\textit{len}$ runs from $2$ to $n$. For a start $i$ and a right end $j=i+\textit{len}-1$, let $\textit{delta}=\textit{nums}[i]-\textit{nums}[j]$. Taking only these two endpoints gives length $2$ and difference $\textit{delta}$. Dropping the right endpoint or the left endpoint leaves the difference unchanged, so the transitions are $f(\textit{len}-1,i,k)$ and $f(\textit{len}-1,i+1,k)$. Taking both endpoints uses the inner difference index $k-\textit{delta}$ and adds $2$ to the length. For the current length, only differences whose absolute value is at most $\lfloor\textit{len}/2\rfloor\cdot v$ are computed.

The answer is $f(n,0,m)$, the maximum length on the whole array with difference $0$.

The time complexity is $O(n^{3}\times v)$, and the space complexity is $O(n^{2}\times v)$, where $n$ is the length of the array and $v$ is the difference between the maximum and the minimum of $\textit{nums}$.

<!-- tabs:start -->

#### Python3

```python
class Solution:
    def longestMirrorSubsequence(self, nums: list[int]) -> int:
        n = len(nums)
        mn, mx = min(nums), max(nums)
        v = mx - mn
        m = n // 2 * v
        w = m * 2 + 1

        prev = [[-inf] * w for _ in range(n)]
        for i in range(n):
            prev[i][m] = 1

        prev2 = None

        for length in range(2, n + 1):
            sz = n - length + 1
            cur = [[-inf] * w for _ in range(sz)]

            bound = length // 2 * v
            lo = m - bound
            hi = m + bound

            for i in range(sz):
                j = i + length - 1
                delta = nums[i] - nums[j]
                cur[i][delta + m] = 2

                for k in range(lo, hi + 1):
                    cur[i][k] = max(cur[i][k], prev[i][k], prev[i + 1][k])

                    kk = k - delta
                    if length >= 3 and 0 <= kk < w:
                        cur[i][k] = max(cur[i][k], prev2[i + 1][kk] + 2)

            prev2 = prev
            prev = cur

        return prev[0][m]
```

<!-- tabs:end -->

<!-- solution:end -->

<!-- problem:end -->
