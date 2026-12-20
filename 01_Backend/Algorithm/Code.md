# 算法代码合集

[题目索引](README.md) · [解题笔记](Algorithm.md)

每道题单独提交，使用 LeetCode 的 C++ 环境。

## 43-字符串相乘

[返回思路](Algorithm.md#43-字符串相乘)

```cpp
class Solution {
public:
    string multiply(string num1, string num2) {
        reverse(num1.begin(), num1.end());
        reverse(num2.begin(), num2.end());
        const int m = num1.size(), n = num2.size();
        vector<int> digits(m + n);

        // 先累加同一数位上的乘积，暂不进位。
        for (int i = 0; i < m; ++i) {
            for (int j = 0; j < n; ++j) {
                digits[i + j] += (num1[i] - '0') * (num2[j] - '0');
            }
        }

        string result;
        int carry = 0;
        for (int value : digits) {
            int sum = value + carry;
            result.push_back('0' + sum % 10);
            carry = sum / 10;
        }

        // 高位在末尾，乘积为零时保留一个 0。
        while (result.size() > 1 && result.back() == '0') {
            result.pop_back();
        }
        reverse(result.begin(), result.end());
        return result;
    }
};
```

## 1047-删除字符串中的所有相邻重复项

[返回思路](Algorithm.md#1047-删除字符串中的所有相邻重复项)

```cpp
class Solution {
public:
    string removeDuplicates(string s) {
        string st;
        for (char ch : s) {
            if (!st.empty() && st.back() == ch) {
                st.pop_back();
            } else {
                st.push_back(ch);
            }
        }
        return st;
    }
};
```
