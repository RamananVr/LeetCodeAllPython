---
comments: true
difficulty: Medium
rating: 2215
source: Weekly Contest 504 Q3
tags:
    - Greedy
    - Array
    - Sorting
    - Heap (Priority Queue)
---

<!-- problem:start -->

# [3947. Maximum Number of Items From Sale II](https://leetcode.com/problems/maximum-number-of-items-from-sale-ii)

## Description

<!-- description:start -->

<p>You are given a 2D integer array <code>items</code>, where <code>items[i] = [factor<sub>i</sub>, price<sub>i</sub>]</code> represents the <code>i<sup>th</sup></code> item. You are also given an integer <code>budget</code>.</p>

<p>There are unlimited copies of each item available for purchase. You may buy any number of copies of any items such that the total cost of the purchased copies is at most <code>budget</code>.</p>

<p>After buying items, you may receive free copies according to the following rules:</p>

<ul>
	<li>Each purchased copy of item <code>i</code> can give you <strong>at most one</strong> free copy of another item <code>j</code>.</li>
	<li>The free item must satisfy <code>i != j</code> and <code>factor<sub>i</sub></code> divides <code>factor<sub>j</sub></code>.</li>
	<li>For each ordered pair <code>(i, j)</code>, you can receive a free copy of item <code>j</code> from purchases of item <code>i</code> <strong>at most once</strong>, regardless of how many copies of item <code>i</code> you buy.</li>
	<li>The same item <code>j</code> can be received multiple times for free if it is received from purchases of different item types.</li>
</ul>

<p>Return the <strong>maximum total number of item copies</strong> you can obtain, including both purchased copies and free copies, while spending at most <code>budget</code> on purchased items.</p>

<p>&nbsp;</p>
<p><strong class="example">Example 1:</strong></p>

<div class="example-block">
<p><strong>Input:</strong> <span class="example-io">items = [[1,6],[2,4],[3,5]], budget = 19</span></p>

<p><strong>Output:</strong> <span class="example-io">5</span></p>

<p><strong>Explanation:</strong></p>

<ul>
	<li>You can buy 2 copies of item 0 and 1 copy of item 1 for a total cost of <code>2 * 6 + 4 = 16</code>, which is not greater than <code>budget = 19</code>.</li>
	<li>One purchased copy of item 0 gives 1 free copy of item 1, because <code>factor<sub>0</sub> = 1</code> divides <code>factor<sub>1</sub> = 2</code>.</li>
	<li>The other purchased copy of item 0 gives 1 free copy of item 2, because <code>factor<sub>0</sub> = 1</code> divides <code>factor<sub>2</sub> = 3</code>.</li>
	<li>You leave with 3 purchased copies and 2 free copies, for a total of 5 item copies.</li>
</ul>
</div>

<p><strong class="example">Example 2:</strong></p>

<div class="example-block">
<p><strong>Input:</strong> <span class="example-io">items = [[2,8],[1,10],[6,6],[4,12],[5,20],[5,17]], budget = 35</span></p>

<p><strong>Output:</strong> <span class="example-io">7</span></p>

<p><strong>Explanation:</strong></p>

<ul>
	<li>You can buy 2 copies of item 0, 1 copy of item 1, and 1 copy of item 2 for a total cost of <code>2 * 8 + 10 + 6 = 32</code>, which is not greater than <code>budget = 35</code>.</li>
	<li>One purchased copy of item 0 gives 1 free copy of item 2, because <code>factor<sub>0</sub> = 2</code> divides <code>factor<sub>2</sub> = 6</code>.</li>
	<li>The other purchased copy of item 0 gives 1 free copy of item 3, because <code>factor<sub>0</sub> = 2</code> divides <code>factor<sub>3</sub> = 4</code>.</li>
	<li>The purchased copy of item 1 gives 1 free copy of item 2, because <code>factor<sub>1</sub> = 1</code> divides <code>factor<sub>2</sub> = 6</code>.</li>
	<li>Buying item 2 gives no free copy, because <code>factor<sub>2</sub> = 6</code> does not divide the factor of any other item.</li>
	<li>You leave with 4 purchased copies and 3 free copies, for a total of 7 item copies.</li>
</ul>
</div>

<p>&nbsp;</p>
<p><strong>Constraints:</strong></p>

<ul>
	<li><code>1 &lt;= items.length &lt;= 10<sup>5</sup></code></li>
	<li><code>items[i] = [factor<sub>i</sub>, price<sub>i</sub>]</code></li>
	<li><code>1 &lt;= factor<sub>i</sub> &lt;= items.length</code></li>
	<li><code>1 &lt;= price<sub>i</sub> &lt;= 10<sup>9</sup></code></li>
	<li><code>1 &lt;= budget &lt;= 10<sup>9</sup></code></li>
</ul>

<!-- description:end -->

## Solutions

<!-- solution:start -->

### Solution 1: Greedy

<!-- thinking:start -->

> **Thinking**
>
> $n$ reaches $10^5$ and the budget reaches $10^9$, so a knapsack over the budget does not fit.
>
> Buying one item can unlock at most one other item whose factor it divides, and each ordered pair can be used only once. The number of gifts one item can trigger is therefore the number of item types whose factor is a multiple of its factor, minus one.
>
> One purchase plus one gift yields two items, and that is worthwhile only when the price is strictly less than the cost of two cheapest items. Cheaper pairs are better, so the candidates are taken in increasing price order.
>
> Count every factor's gift quota by enumerating multiples, then sort by price. If the current quota cannot be filled, the remaining budget cannot pay for an equally expensive or costlier pair, so the scan stops and the rest of the budget buys the cheapest item.

<!-- thinking:end -->

Buying an item whose factor is $f$ can earn one free item: the two items are different types, $f$ divides the other factor, and each ordered pair is used at most once. Let $\textit{freq}[f]$ be the number of item types whose factor equals $f$, and let $\textit{divCount}[f]$ be the number whose factor is a multiple of $f$. An item of factor $f$ yields at most $\textit{divCount}[f]-1$ gifts. $\textit{divCount}$ is filled by enumerating multiples.

Let $p_{\min}$ be the lowest price. Paying $p$ for one item and receiving one gift produces two items. Buying two copies of the cheapest item costs $2p_{\min}$. Only items with $p<2p_{\min}$ and a positive gift quota are useful, and they are bought in increasing order of $p$. If the current quota is $g$, buy $t=\min(g,\lfloor\textit{budget}/p\rfloor)$ copies, add $2t$ to the answer, and subtract $tp$ from the budget. When $t<g$, the remaining budget is less than $p$. Later items are no cheaper, so the scan stops. The leftover budget is spent on items of price $p_{\min}$.

The time complexity is $O(n\log n)$, and the space complexity is $O(n)$, where $n$ is the number of item types.

<!-- tabs:start -->

#### Python3

```python
class Solution:
    def maximumSaleItems(self, items: list[list[int]], budget: int) -> int:
        n = len(items)
        freq = [0] * (n + 1)
        min_price = float('inf')

        for factor, price in items:
            freq[factor] += 1
            if price < min_price:
                min_price = price

        div_count = [0] * (n + 1)
        for f in range(1, n + 1):
            if freq[f]:
                for m in range(f, n + 1, f):
                    div_count[f] += freq[m]

        sorted_items = sorted((price, div_count[factor] - 1) for factor, price in items)

        ans = 0
        rem = budget
        limit = 2 * min_price

        for price, gain in sorted_items:
            if price >= limit:
                break
            if gain <= 0:
                continue

            can_buy = min(gain, rem // price)
            ans += can_buy * 2
            rem -= can_buy * price

            if can_buy < gain:
                break

        ans += rem // min_price
        return ans
```

<!-- tabs:end -->

<!-- solution:end -->

<!-- problem:end -->
