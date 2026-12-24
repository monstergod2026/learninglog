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

## 206-反转链表

[返回思路](Algorithm.md#206-反转链表)

```cpp
class Solution {
public:
    ListNode* reverseList(ListNode* head) {
        if (!head || !head->next) return head;
        ListNode* newHead = reverseList(head->next);
        head->next->next = head;
        head->next = nullptr;
        return newHead;
    }
};
```

## 18-四数之和

[返回思路](Algorithm.md#18-四数之和)

```cpp
class Solution {
public:
    vector<vector<int>> fourSum(vector<int>& nums, int target) {
        sort(nums.begin(), nums.end());
        const int n = nums.size();
        vector<vector<int>> answer;
        for (int i = 0; i + 3 < n; ++i) {
            if (i > 0 && nums[i] == nums[i - 1]) continue;
            for (int j = i + 1; j + 2 < n; ++j) {
                if (j > i + 1 && nums[j] == nums[j - 1]) continue;
                int left = j + 1, right = n - 1;
                while (left < right) {
                    long long sum = 0LL + nums[i] + nums[j] + nums[left] + nums[right];
                    if (sum < target) {
                        ++left;
                    } else if (sum > target) {
                        --right;
                    } else {
                        answer.push_back({nums[i], nums[j], nums[left], nums[right]});
                        int low = nums[left], high = nums[right];
                        while (left < right && nums[left] == low) ++left;
                        while (left < right && nums[right] == high) --right;
                    }
                }
            }
        }
        return answer;
    }
};
```

## 429-N叉树的层序遍历

[返回思路](Algorithm.md#429-N叉树的层序遍历)

```cpp
class Solution {
public:
    vector<vector<int>> levelOrder(Node* root) {
        vector<vector<int>> result;
        if (!root) return result;
        queue<Node*> pending;
        pending.push(root);
        while (!pending.empty()) {
            int count = pending.size();
            vector<int> level;
            while (count-- > 0) {
                Node* current = pending.front();
                pending.pop();
                level.push_back(current->val);
                for (Node* child : current->children) {
                    if (child) pending.push(child);
                }
            }
            result.push_back(move(level));
        }
        return result;
    }
};
```

## 946-验证栈序列

[返回思路](Algorithm.md#946-验证栈序列)

```cpp
class Solution {
public:
    bool validateStackSequences(vector<int>& pushed, vector<int>& popped) {
        stack<int> pending;
        size_t i = 0;
        for (int value : pushed) {
            pending.push(value);
            while (!pending.empty() && i < popped.size() && pending.top() == popped[i]) {
                pending.pop();
                ++i;
            }
        }
        return pending.empty() && i == popped.size();
    }
};
```

## 面试题08-01-三步问题

[返回思路](Algorithm.md#面试题08-01-三步问题)

```cpp
class Solution {
public:
    int waysToStep(int n) {
        constexpr int mod = 1000000007;
        if (n <= 1) return 1;
        int first = 1, second = 1, third = 2;
        for (int i = 3; i <= n; ++i) {
            int next = (0LL + first + second + third) % mod;
            first = second;
            second = third;
            third = next;
        }
        return third;
    }
};
```
