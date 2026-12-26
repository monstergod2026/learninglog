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

## 42-接雨水

[返回思路](Algorithm.md#42-接雨水)

```cpp
class Solution {
public:
    int trap(vector<int>& height) {
        int left = 0, right = static_cast<int>(height.size()) - 1;
        int leftMax = 0, rightMax = 0, water = 0;
        while (left < right) {
            leftMax = max(leftMax, height[left]);
            rightMax = max(rightMax, height[right]);
            if (leftMax <= rightMax) {
                water += leftMax - height[left++];
            } else {
                water += rightMax - height[right--];
            }
        }
        return water;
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

## 103-二叉树的锯齿形层序遍历

[返回思路](Algorithm.md#103-二叉树的锯齿形层序遍历)

```cpp
class Solution {
public:
    vector<vector<int>> zigzagLevelOrder(TreeNode* root) {
        vector<vector<int>> result;
        if (!root) return result;
        queue<TreeNode*> q;
        q.push(root);
        bool forward = true;
        while (!q.empty()) {
            int n = q.size();
            result.emplace_back(n);
            for (int i = 0; i < n; ++i) {
                auto node = q.front();
                q.pop();
                result.back()[forward ? i : n - 1 - i] = node->val;
                if (node->left) q.push(node->left);
                if (node->right) q.push(node->right);
            }
            forward = !forward;
        }
        return result;
    }
};
```

## 662-二叉树最大宽度

[返回思路](Algorithm.md#662-二叉树最大宽度)

```cpp
class Solution {
public:
    int widthOfBinaryTree(TreeNode* root) {
        if (!root) return 0;
        using Index = unsigned long long;
        queue<pair<TreeNode*, Index>> q;
        q.emplace(root, 0);
        Index best = 0;
        while (!q.empty()) {
            Index base = q.front().second;
            Index pos = 0;
            for (int n = q.size(); n > 0; --n) {
                auto [node, index] = q.front();
                q.pop();
                pos = index - base;
                if (node->left) q.emplace(node->left, 2 * pos);
                if (node->right) q.emplace(node->right, 2 * pos + 1);
            }
            best = max(best, pos + 1);
        }
        return static_cast<int>(best);
    }
};
```

## 515-在每个树行中找最大值

[返回思路](Algorithm.md#515-在每个树行中找最大值)

```cpp
class Solution {
public:
    vector<int> largestValues(TreeNode* root) {
        vector<int> result;
        if (!root) return result;
        queue<TreeNode*> q;
        q.push(root);
        while (!q.empty()) {
            int largest = q.front()->val;
            for (int n = q.size(); n > 0; --n) {
                auto node = q.front();
                q.pop();
                largest = max(largest, node->val);
                if (node->left) q.push(node->left);
                if (node->right) q.push(node->right);
            }
            result.push_back(largest);
        }
        return result;
    }
};
```

## 1046-最后一块石头的重量

[返回思路](Algorithm.md#1046-最后一块石头的重量)

```cpp
class Solution {
public:
    int lastStoneWeight(vector<int>& stones) {
        priority_queue<int> heap(stones.begin(), stones.end());
        while (heap.size() > 1) {
            int first = heap.top();
            heap.pop();
            int second = heap.top();
            heap.pop();
            if (first > second) heap.push(first - second);
        }
        return heap.empty() ? 0 : heap.top();
    }
};
```

## 200-岛屿数量

[返回思路](Algorithm.md#200-岛屿数量)

```cpp
class Solution {
    void dfs(vector<vector<char>>& grid, int r, int c) {
        const int m = grid.size(), n = grid[0].size();
        if (r < 0 || c < 0 || r >= m || c >= n || grid[r][c] != '1') return;
        grid[r][c] = '0';
        dfs(grid, r - 1, c);
        dfs(grid, r + 1, c);
        dfs(grid, r, c - 1);
        dfs(grid, r, c + 1);
    }

public:
    int numIslands(vector<vector<char>>& grid) {
        if (grid.empty() || grid[0].empty()) return 0;
        const int m = grid.size(), n = grid[0].size();
        int islands = 0;
        for (int i = 0; i < m; ++i) {
            for (int j = 0; j < n; ++j) {
                if (grid[i][j] == '1') {
                    ++islands;
                    dfs(grid, i, j);
                }
            }
        }
        return islands;
    }
};
```

## 994-腐烂的橘子

[返回思路](Algorithm.md#994-腐烂的橘子)

```cpp
class Solution {
public:
    int orangesRotting(vector<vector<int>>& grid) {
        if (grid.empty() || grid[0].empty()) return 0;
        const int m = grid.size(), n = grid[0].size();
        queue<pair<int, int>> q;
        int fresh = 0;
        for (int i = 0; i < m; ++i) {
            for (int j = 0; j < n; ++j) {
                if (grid[i][j] == 1) {
                    ++fresh;
                } else if (grid[i][j] == 2) {
                    q.emplace(i, j);
                }
            }
        }

        constexpr int dirs[4][2] = {{-1, 0}, {1, 0}, {0, -1}, {0, 1}};
        int minutes = 0;
        while (!q.empty() && fresh > 0) {
            for (int k = q.size(); k > 0; --k) {
                auto [r, c] = q.front();
                q.pop();
                for (const auto& [dr, dc] : dirs) {
                    int nr = r + dr, nc = c + dc;
                    if (nr >= 0 && nr < m && nc >= 0 && nc < n && grid[nr][nc] == 1) {
                        grid[nr][nc] = 2;
                        q.emplace(nr, nc);
                        --fresh;
                    }
                }
            }
            ++minutes;
        }
        return fresh == 0 ? minutes : -1;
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

## 64-最小路径和

[返回思路](Algorithm.md#64-最小路径和)

```cpp
class Solution {
public:
    int minPathSum(vector<vector<int>>& grid) {
        const int m = grid.size(), n = grid[0].size();
        vector<int> dp(n);
        dp[0] = grid[0][0];
        for (int j = 1; j < n; ++j) {
            dp[j] = dp[j - 1] + grid[0][j];
        }
        for (int i = 1; i < m; ++i) {
            dp[0] += grid[i][0];
            for (int j = 1; j < n; ++j) {
                dp[j] = grid[i][j] + min(dp[j - 1], dp[j]);
            }
        }
        return dp[n - 1];
    }
};
```
