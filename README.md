#  LeetCode 1470: Shuffle the Array

##  Description
Given an array `nums` of $2n$ elements in the form $[x_1, x_2, ..., x_n, y_1, y_2, ..., y_n]$, return the array in the form $[x_1, y_1, x_2, y_2, ..., x_n, y_n]$.

## Logic
To shuffle the array, we iterate through the first half ($n$ elements) and place them into a new result array:
*   The **x-elements** (from index $0$ to $n-1$) go into **even** positions ($2 \times i$).
*   The **y-elements** (from index $n$ to $2n-1$) go into **odd** positions ($2 \times i + 1$).

##  Performance
*   **Time Complexity:** $O(n)$ — We iterate through the array once.
*   **Space Complexity:** $O(n)$ — We create a new array to store the result.
