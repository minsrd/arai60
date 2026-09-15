# 703. Kth Largest Element in a Stream

## 問題
- https://leetcode.com/problems/kth-largest-element-in-a-stream/description/

## step1（passさせる）

- 方法が思いつかず、解答例の方針を見た。
- ヒープの長さを常にkに保っておけば、k番目までの要素を持つことになる。

```go
type IntHeap []int

func (h IntHeap) Len() int { 
    return len(h) 
}

func (h IntHeap) Less(i, j int) bool {
	return h[i] < h[j]
}

func (h IntHeap) Swap(i, j int) {
	h[i], h[j] = h[j], h[i]
}

func (h *IntHeap) Push(x any) {
	*h = append(*h, x.(int))
}

func (h *IntHeap) Pop() any {
	item := (*h)[len(*h)-1]
	*h = (*h)[:len(*h)-1]
	return item
}

type KthLargest struct {
	h *IntHeap
	k int
}

func Constructor(k int, nums []int) KthLargest {
	h := &IntHeap{}
	for _, num := range nums {
		heap.Push(h, num)
		if len(*h) > k {
			heap.Pop(h)
		}
	}

	return KthLargest{
		h: h,
		k: k,
	}
}

func (this *KthLargest) Add(val int) int {
	heap.Push(this.h, val)
	if len(*this.h) > this.k {
		heap.Pop(this.h)
	}
	return (*this.h)[0]
}
```

- ```h *IntHeap```をポインタで持つ必要はなかった

## step2（他の人のコードを読み、コードを整える）

- https://github.com/MA-yo-TA/leetcode/pull/9/changes
  - ConstructorでもAddを呼んで処理を共通化している。
  - Pythonでの実装を見ると、Goでheapを使うのはインターフェースを実装する必要があって手間がかかるなと思う。
- https://github.com/hroc135/leetcode/pull/8/changes
  - 毎回配列全体をソートし、k番目の値を返す
  - Goのslices.Sortはpdqsort(pattern-defeating quicksort)を採用しており、ほぼソート済の配列はO(n)で処理できる。
    - https://github.com/golang/go/blob/release-branch.go1.23/src/slices/sort.go#L16
    - c++のsort実装などに使われているintrosortがベースになっているが、計算量が多くなりがちないくつかのパターンを検知して改善している(ほぼソート済の配列かを判定してinsertion sortにしたり、pivotの左右の要素数にばらつきが多いときにランダムに攪拌するなど)。
    - introsortは基本quicksortを使うが、要素数が少ないときはinsertion sortを使って計算コストを抑え、再帰深さが深くなりすぎたときはheap sortを使うことで最悪計算量をO(nlogn)に抑える


**ソートする方法**
```go
type KthLargest struct {
	nums []int
	k    int
}

func Constructor(k int, nums []int) KthLargest {
    sortByDescendingOrder(nums)
	return KthLargest{
		nums: nums,
		k:    k,
	}
}

func (this *KthLargest) Add(val int) int {
	this.nums = append(this.nums, val)
    sortByDescendingOrder(this.nums)
    return this.nums[this.k-1]
}

func sortByDescendingOrder(nums []int) {
	slices.SortFunc(nums, func(a, b int) int { return cmp.Compare(b, a) })
}
```

**ヒープを使う方法**
```go
type intHeap []int

func (h intHeap) Len() int {
	return len(h)
}

func (h intHeap) Less(i, j int) bool {
	return h[i] < h[j]
}

func (h intHeap) Swap(i, j int) {
	h[i], h[j] = h[j], h[i]
}

func (h *intHeap) Push(x any) {
	*h = append(*h, x.(int))
}

func (h *intHeap) Pop() any {
	value := (*h)[len(*h)-1]
	*h = (*h)[:len(*h)-1]
	return value
}

type KthLargest struct {
	intHeap intHeap
	k       int
}

func Constructor(k int, nums []int) KthLargest {
	KthLargest := KthLargest{
		intHeap: intHeap{},
		k:       k,
	}
	for _, num := range nums {
		KthLargest.Add(num)
	}
	return KthLargest

}

func (this *KthLargest) Add(val int) int {
	heap.Push(&this.intHeap, val)
	if len(this.intHeap) > this.k {
		heap.Pop(&this.intHeap)
	}
	return this.intHeap[0]
}
```

## step3（3回連続で10分以内にpassさせる）

```go
type intHeap []int

func (h intHeap) Len() int {
	return len(h)
}

func (h intHeap) Less(i, j int) bool {
	return h[i] < h[j]
}

func (h intHeap) Swap(i, j int) {
	h[i], h[j] = h[j], h[i]
}

func (h *intHeap) Push(x any) {
	*h = append(*h, x.(int))
}

func (h *intHeap) Pop() any {
	value := (*h)[len(*h)-1]
	*h = (*h)[:len(*h)-1]
	return value
}

type KthLargest struct {
	intHeap intHeap
	k       int
}

func Constructor(k int, nums []int) KthLargest {
	kthLargest := KthLargest{
		k: k,
	}
	for _, num := range nums {
		kthLargest.Add(num)
	}
	return kthLargest
}

func (this *KthLargest) Add(val int) int {
	heap.Push(&this.intHeap, val)
	if len(this.intHeap) > this.k {
		heap.Pop(&this.intHeap)
	}
	return this.intHeap[0]
}
```


