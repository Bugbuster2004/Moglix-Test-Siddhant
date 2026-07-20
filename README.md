# Moglix-Test-Siddhant
Coding problem assignment by MOGLIX
# Longest Valid (well-formed) Parentheses

## Approach
- Use a stack to store **indices**.
- Initialize the stack with `-1` as a sentinel to handle valid substrings starting from index `0`.
- Push the index of every `'('`.
- For every `')'`, pop the stack:
  - If the stack becomes empty, push the current index as the new boundary.
  - Otherwise, update the maximum length using:
    ```cpp
    ans = max(ans, i - st.top());
    ```

## Complexity Analysis
- **Time Complexity:** `O(n)`  
  Each index is pushed and popped at most once.

- **Space Complexity:** `O(n)`  
  In the worst case, the stack stores all opening parentheses.

## Code

```cpp
class Solution {
public:
    int longestValidParentheses(string s) {
        stack<int> st;
        st.push(-1);
        int ans = 0;

        for (int i = 0; i < s.length(); i++) {
            if (s[i] == '(') {
                st.push(i);
            } else {
                st.pop();
                if (st.empty()) {
                    st.push(i);
                } else {
                    ans = max(ans, i - st.top());
                }
            }
        }
        return ans;
    }
};
```
