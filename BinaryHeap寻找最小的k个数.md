> 输入整数数组 arr ，找出其中最小的 k 个数。例如，输入4、5、1、6、2、7、3、8这8个数字，则最小的4个数字是1、2、3、4。

解决这个问题的方法有三种：
* 暴力解法，sort
* 堆
* 快速排序

堆有很多种实现方式，具体参考  [https://en.wikipedia.org/wiki/Heap_(data_structure)](https://en.wikipedia.org/wiki/Heap_(data_structure))，其中最简单实现的是二叉堆，而且代码阅读起来通俗易懂。

JS中没有二叉堆的数据结构，我们需要用代码去实现它。


```js

class BinaryHeap {
  
  constructor (arr) {
    this.list = []
    if (Array.isArray(arr)) {
      arr.forEach(this.insert.bind(this))
    }
  }

  insert (val) {
    const { list, swap } = this
    list.push(val)
    let point = list.length - 1
    while (point) {
      const parent = Math.floor((point - 1) / 2)
      if (list[point] <= list[parent]) {
        break
      }
      this.swap(point, parent)
      point = parent
    }
  }

  deleteTop () {
    const { list } = this
    if (!list.length) return null
    this.swap(0, list.length - 1)
    const res = list.pop()
    const len = list.length
    let index = 0
    let exchange = index * 2 + 1
    while (exchange < len) {
      // 取左右child中较大的那个，作为置换
      let rightChild = index * 2 + 2
      if (list[exchange] < list[rightChild] && rightChild < len) {
        exchange = rightChild
      }
      if (list[exchange] <= list[index]) {
        break
      }
      this.swap(index, exchange)
      index = exchange
      exchange = index * 2 + 1
    }
    return res
  }

  show () {
    return this.list
  }

  top () {
    if (!this.list.length) return null
    return this.list[0]
  }

  swap (i, j) {
    [this.list[i], this.list[j]] = [this.list[j], this.list[i]]
  }

}

var getLeastNumbers = function(arr, k) {
   const len = arr.length
   if (len <= k) return arr
   const heap = new BinaryHeap(arr.slice(0, k))
   for (let i = k; i < len; i++) {
       if (heap.top() > arr[i]) {
            heap.deleteTop()
            heap.insert(arr[i])
       }
   }
   return heap.list
};

const arr = [222, 33, 114, 52, 0, -19, -299, 92, 94, -1]

console.log(getLeastNumbers(arr, 8));

// [94, 92, 33, 52, 0, -19, -299, -1]
```

复杂度分析：

时间复杂度：O(nlogk)，其中 n 是数组 arr 的长度。由于大根堆实时维护前 k 小值，所以插入删除都是 O(logk) 的时间复杂度，最坏情况下数组里 n 个数都会插入，所以一共需要 O(nlogk) 的时间复杂度。

空间复杂度：O(k)，因为大根堆里最多 k 个数。