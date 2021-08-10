## 1 什么是回溯

全称：搜索与回溯法。

递归算法的一个分支。递归根据思路大致分为三类：泛型递归、分治、回溯。

“回溯”指的是“状态重置”，可以理解为“回到过去”、“恢复现场”，是在编码的过程中，是为了节约空间而使用的一种技巧。而回溯其实是“深度优先遍历”特有的一种现象。之所以是“深度优先遍历”，是因为我们要解决的问题通常是在一棵树上完成的，在这棵树上搜索需要的答案，一般使用深度优先遍历。

## 2 思路
解决一个回溯问题，实际上就是一个决策树的遍历过程。

只需要思考 3 个问题：

1、路径：也就是已经做出的选择。

2、选择列表：也就是你当前可以做的选择。

3、结束条件：也就是到达决策树底层，无法再做选择的条件。

## 3 特点
不像动态规划存在重叠子问题可以优化，回溯算法就是纯暴力穷举，复杂度一般都很高。

## 4 解题思路框架

回溯算法的框架：

```js
const result = []
function backtrack(路径, 选择列表) {
    if 满足结束条件:
        result.push(路径)
        return
    
    for 选择 of 选择列表:
        做选择
        backtrack(路径, 选择列表)
        撤销选择
}
```

## 5 全排列

题目链接：https://leetcode-cn.com/problems/permutations/

题目描述：给定一个 没有重复 数字的序列，返回其所有可能的全排列。

举例：
```
输入: [1,2,3]
输出:
[
  [1,2,3],
  [1,3,2],
  [2,1,3],
  [2,3,1],
  [3,1,2],
  [3,2,1]
]
```

结合上面的回溯模板：

```js
var permute = function(nums) {
    const result = []
    backTrack(nums, result, [])
    return result
};

function backTrack (nums, result, track) {
    if (track.length === nums.length) {
        result.push([...track])
        return
    }
    for (let i = 0; i < nums.length; i++) {
        if (track.includes(nums[i])) {
            continue
        }
        track.push(nums[i])
        backTrack(nums, result, track)
        track.pop()
    }
}
```


## 6 N皇后

题目链接：https://leetcode-cn.com/problems/n-queens/

题目描述：给一个 N×N 的棋盘，让你放置 N 个皇后，使得它们不能互相攻击

>  皇后，是国际象棋中的棋子，意味着国王的妻子。皇后只做一件事，那就是“吃子”。当她遇见可以吃的棋子时，就迅速冲上去吃掉棋子。当然，她横、竖、斜都可走一到七步，可进可退。（引用自 百度百科 - 皇后 ）

🍺使用上面的回溯模板：

```js
var solveNQueens = function(n) {
    const result = []
    // 构造row = n  col = n的棋盘
    const board =  Array.from({ length: n }, () => new Array(n).fill('.'))
    // 从row = 0开始
    backQueen(0, board, result)
    return result
};

function backQueen (row, board, result) {
    board = board.slice()
    // 递归 break 条件
    if (row === board.length) {
        result.push(board.map(item => item.join('')))
        return
    }

    for (let col = 0; col < board.length; col++) {
        // 剔除不合法的路径
        if (!isValid(board, row, col)) {
            continue
        }
        // 做选择
        console.log(row, col)
        board[row][col] = 'Q'
        // 进入下一行决策
        backQueen(row + 1, board, result)
        // 撤销选择，回溯
        board[row][col] = '.'
    }
}

function isValid (board, row, col) {
    const len = board.length
    // 首先检查列中是否有皇后冲突
    for (let i = 0; i < len; i++) {
        if (board[i][col] === 'Q') {
            return false
        }
    }

    // 检查当前的右上方，会不会皇后冲突
    for (let i = row - 1, j = col + 1; i >=0 && j < len; i--, j++) {
        if (board[i][j] === 'Q') {
            return false
        }
    }

    // 检查当前的左上方，会不会皇后冲突
    for (let i = row - 1, j = col - 1; i >= 0 && j >= 0; i--, j--) {
        if (board[i][j] === 'Q') {
            return false
        }
    }

    return true
}
```

这个解法不是复杂度最优的，不过结合上面的回溯模板，代码会很直观