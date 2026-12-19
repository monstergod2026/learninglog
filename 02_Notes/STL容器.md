# STL容器

[学习笔记](README.md) · [相关题目](../01_Backend/C++/README.md)

## 容器底层结构

| 容器 | 常见底层结构 | 特点 |
| --- | --- | --- |
| vector | 连续数组 | 随机访问、尾插效率高 |
| list | 双向链表 | 任意已知位置插删 O(1) |
| forward_list | 单向链表 | 仅支持向前遍历 |
| deque | 分段连续空间 | 支持头尾插删和随机访问 |
| map | 红黑树 | 有序键值对 |
| set | 红黑树 | 有序、不重复 |
| unordered_map | 哈希表 | 平均 O(1) 查找 |
| unordered_set | 哈希表 | 无序、不重复 |
| stack | 默认 deque | 后进先出 |
| queue | 默认 deque | 先进先出 |
| priority_queue | 默认 vector + 二叉堆 | 优先级出队 |

## 迭代器失效

| 容器 | 插入 | 删除 |
| --- | --- | --- |
| vector | 扩容则全部失效，否则插入位置及之后失效 | 删除位置及之后失效 |
| list | 不失效 | 仅被删除节点失效 |
| map/set | 不失效 | 仅被删除节点失效 |
| unordered_map/set | rehash 导致迭代器失效 | 仅被删除节点失效 |

补充：unordered 容器发生 rehash 时，元素的引用和指针不会因此失效。

list 的迭代器本质上可以理解为封装节点指针的类，通过重载 `++`、`--`、`*` 实现遍历和访问。

## push_back 与 emplace_back

```
v.push_back(A(10));
v.emplace_back(10);
```

前者需要构造临时对象，再移动或拷贝到容器；后者通过完美转发直接在容器存储位置构造对象。

但 `emplace_back` 并不意味着一定没有拷贝或移动，例如 vector 扩容时，已有元素仍可能需要移动或拷贝。
