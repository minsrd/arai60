# 206. Reverse Linked List

## 問題
- https://leetcode.com/problems/reverse-linked-list/description/

## step1（passさせる）

- stackにいったんすべて積み、stackの上からつなぎ直せばよい。

```go
/**
 * Definition for singly-linked list.
 * type ListNode struct {
 *     Val int
 *     Next *ListNode
 * }
 */
func reverseList(head *ListNode) *ListNode {
	stack := []*ListNode{}
	node := head
	for node != nil {
		stack = append(stack, node)
		node = node.Next
	}
	dummy := &ListNode{}
	tail := dummy
	for len(stack) > 0 {
		tail.Next = stack[len(stack)-1]
		stack = stack[:len(stack)-1]
		tail = tail.Next
	}
	tail.Next = nil
	return dummy.Next
}
```

- 最初```tail.Next = nil```を書かずにRuntime Errorだった。
- 自力で再帰でも解いてみようとしたが、どこを下流に任せればよいのか分からず時間切れ。


## step2（他の人のコードを読み、コードを整える）
- https://github.com/X-XsleepZzz/leetcode/pull/10/changes
  - stackに番兵としてnilを入れておけば```tail.Next = nil```は不要
- https://discord.com/channels/1084280443945353267/1231966485610758196/1239417493211320382
  - 再帰で下流から受け取りたい情報は逆順に入れ替えたリストの先頭と末尾。確かに。
- https://github.com/t0hsumi/leetcode/pull/7/changes
  - 後ろから付け替える再帰と先頭を付け替える再帰がある。先頭を付け替える再帰は、反転済のリスト先頭と見反転リスト先頭を受け取り、反転済リスト先頭に未反転リストの先頭ノードを追加する。末尾再帰の形。

**後ろから付け替える再帰**
```go
func reverseList(head *ListNode) *ListNode {
    if head == nil || head.Next == nil{
        return head
    }

    newHead := reverseList(head.Next)
    head.Next.Next = head
    head.Next = nil
    return newHead
}
```

**先頭を付け替える再帰**
```go
func reverseList(head *ListNode) *ListNode {
	return reverse(head, nil)
}

func reverse(head *ListNode, reversedHead *ListNode) *ListNode {
	if head == nil {
		return reversedHead
	}
	next := head.Next
	head.Next = reversedHead
	reversedHead = head
	return reverse(next, reversedHead)
}
```

- https://github.com/tarinaihitori/leetcode/pull/6/changes
  - 地道にループで前後を入れ替える方法
  - 末尾再帰をループに書き換えるとこの方法になる
- https://github.com/t0hsumi/leetcode/pull/7/changes
  - previousという名前は、ループを引き継ぎと考えたときにどんな値かが分かりにくい。previousは反転操作が済んだものなので、それがわかる名前が良い。reversedHeadなど。

**ループで前後を入れ替える方法**
```go
func reverseList(head *ListNode) *ListNode {
	node := head
	var reversedHead *ListNode
	for node != nil {
		next := node.Next
		node.Next = reversedHead
		reversedHead = node
		node = next
	}
	return reversedHead
}
```

## step3（3回連続で10分以内にpassさせる）

- stackよりも地道にひっくり返す方がメモリ消費量も少ないし、1回のループで終わるので読みやすいので良いかなと思った。

```go
func reverseList(head *ListNode) *ListNode {
    node := head
    var reversedHead *ListNode
    for node != nil{
        next := node.Next
        node.Next = reversedHead
        reversedHead = node
        node = next
    }
    return reversedHead
}
```


