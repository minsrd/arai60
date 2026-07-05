# 141. Linked List Cycle

## 問題

- https://leetcode.com/problems/linked-list-cycle/description/

## step1（passさせる）

- サイクルに入りこめば必ず同じノードを訪れる。setに訪れたノードを記録して同じものが出てきたかを検出すればよい。

```go
/**
 * Definition for singly-linked list.
 * type ListNode struct {
 *     Val int
 *     Next *ListNode
 * }
 */
func hasCycle(head *ListNode) bool {
	visitedNodes := map[*ListNode]struct{}{}

	for head != nil {
		if _, exists := visitedNodes[head]; exists {
			return true
		}
		visitedNodes[head] = struct{}{}
		head = head.Next
	}
	return false
}
```

## step2（他の人のコードを読み、コードを整える）

- https://github.com/lightbanana/leetcode/pull/4
  - headは先頭を指すので動かすのは違和感とのこと。確かに別変数に入れ直した方が読みやすそう。
- https://github.com/miyataka/coding-practice/pull/1
  - `seen := map[*ListNode]bool{}`として巡回済ノードをtrueにすれば存在判定を`if seen[node]`のように簡潔に書ける。一方、Setとしての意味を強く持たせたいなら現状の`visitedNodes := map[*ListNode]struct{}{}`がよさそう。今回の問題についてはどちらでもよさそうだが、trueとfalseという変数が増えてしまうので私は`visitedNodes := map[*ListNode]struct{}{}`の方が好み。タイプミスの危険性も減る。
  - 変数名はseenが簡潔でよさそう。Goのスタイルガイドでも、変数のスコープが小さいときは1単語でコードを簡潔に保つとある。今回のスコープは十分小さい。
    - https://google.github.io/styleguide/go/decisions#variable-names
- https://github.com/hroc135/leetcode/pull/1
  - 変数などについて論じるときはスタイルガイドを見ましょうという話。このコメントを読んで上記スタイルガイドを見てみた。
- https://github.com/tk-hirom/Arai60/pull/1
  - Tortoise and Hare algorithm で解ける。1ノード/1ステップのポインタと2ノード/1ステップの2つのポインタを同時にスタートさせれば、サイクル内では距離が1ずつ縮む。よってどこかでかならず追いつく = 同じノードに位置するタイミングがある。
  - 知っていれば使えるというだけの話とのこと。

```go
/**
 * Definition for singly-linked list.
 * type ListNode struct {
 *     Val int
 *     Next *ListNode
 * }
 */
func hasCycle(head *ListNode) bool {
	seen := map[*ListNode]struct{}{}
	current := head

	for current != nil {
		if _, exists := seen[current]; exists {
			return true
		}
		seen[current] = struct{}{}
		current = current.Next
	}
	return false
}
```

---

Tortoise and Hare algorithmを用いた方法でも解いてみる

**failしたコード**
```go
func hasCycle(head *ListNode) bool {
	slow := head
	fast := head

	for fast != nil && fast.Next != nil {
		if slow == fast {
			return true
		}
		slow = slow.Next
		fast = fast.Next.Next
	}
	return false
}
```

- `fast == slow`の条件文をループ先頭に書いてしまいfailしてしまった。
  - Setの時と同じようになんとなくループ先頭で判断してしまった。
  - 頭の中で実際にポインタを動かすことなく、`2通りの速さでポインタを動かして同じノードについたらサイクルがある`という情報だけでコードを書いてしまったことが原因な気がする。
- 変数を`fast, slow = head, head`のように一斉代入するかどうかに推奨があるのか気になった。
  - 推奨のあるなしは見つけられなかったが、if文など単一文しか使えないときや変数の入れかえ(a, b = b, a)に便利と書いてあった。今回はどちらでもよさそうだが、変数が多くなると一斉代入は読みにくそう。if文や変数入れ替えの場合だけ使えばよさそうと思った。
    - https://go.dev/wiki/SimultaneousAssignment



**passしたコード**
```go
func hasCycle(head *ListNode) bool {
	slow := head
	fast := head

	for fast != nil && fast.Next != nil {
		slow = slow.Next
		fast = fast.Next.Next

		if slow == fast {
			return true
		}
	}
	return false
}
```



## step3（3回連続で10分以内にpassさせる）


```go
func hasCycle(head *ListNode) bool {
	seen := map[*ListNode]struct{}{}
	current := head

	for current != nil {
		if _, exists := seen[current]; exists {
			return true
		}
		seen[current] = struct{}{}
		current = current.Next
	}

	return false
}
```

- `seen[head] = struct{}{}`を`seen[head] = struct{}`と書いて一度failした。普段エディタを使っていると勝手に直してくれるので、エディタの補完なしに書くのが以外と難しいと思った。