# 142. Linked List Cycle II

## 問題

- https://leetcode.com/problems/linked-list-cycle-ii/description/

## step1（passさせる）

- 141の問題と同様にLinkedListを順にたどり、2回目にノードを訪れたところがサイクルの始まり

```go
/**
 * Definition for singly-linked list.
 * type ListNode struct {
 *     Val int
 *     Next *ListNode
 * }
 */
func detectCycle(head *ListNode) *ListNode {
	seen := map[*ListNode]struct{}{}
	node := head

	for node != nil {
		if _, exists := seen[node]; exists {
			return node
		}
		seen[node] = struct{}{}
		node = node.Next
	}
	return nil
}
```

- https://github.com/pineappleYogurt/leetCode/pull/3#discussion_r1878290208
  - パズル的な解き方を自然言語で理解する、変更案を作る、コードの説明をする、という練習ができる問題とのこと。実際にやってみる。
  - まずはhttps://discord.com/channels/1084280443945353267/1246383603122966570/1252209488815984710 を確認した。
  - 以下のように理解した
    - 衝突地点からfastとslowをそれぞれ来たルートを速度1で逆走させると、slowがスタート地点に来た時にfastは衝突点にいる。なぜなら往路について衝突時点でfastはslowの2倍の距離を進んでおり、それでもslowと同じ位置にいるということは、slowより余計に進んだ距離の分だけサイクルをちょうどn周しているということだから。ということで、スタート地点と衝突点から同時に速度1で2つのポインタを進めると、スタート地点から動かしたポインタが衝突点へ来たとき、衝突点から動かしたポインタもちょうどn周して再度衝突点にいる。ここでサイクル開始点より先は同じ経路なので、2つのポインタはサイクル開始点で出会う。

```go
func detectCycle(head *ListNode) *ListNode {
	slow := head
	fast := head
	var collisionNode *ListNode

	for {
		if fast == nil || fast.Next == nil {
			return nil
		}

		slow = slow.Next
		fast = fast.Next.Next

		if slow == fast {
			collisionNode = slow
			break
		}
	}

	startPointer := head
	middlePointer := collisionNode

	for startPointer != middlePointer {
		startPointer = startPointer.Next
		middlePointer = middlePointer.Next
	}

	return startPointer
}
```

- スタート地点と衝突地点から同時に動かすポインタに良い名前が思いつかなかった


## step2（他の人のコードを読み、コードを整える）

- スタート地点と衝突地点から同時に動かすポインタの命名について、以下のパターンがあった。
  - slow1, slow2などでどちらもslowと同じ速度であることを示す
  - fast, slowをそのまま使う
    - ウサギとカメと考えるならよさそうな気がするが、fastと書いてあるのに途中からslowと同じ速度で進むのは違和感を感じた。一方変数の数が少ないのでその点では読みやすさがあると思った。
- https://github.com/TORUS0818/leetcode/pull/4
  - Step1でなぜかcollisionNodeという変数を作っていたが不要だと気付いた。
- https://github.com/tayzarnw/LeetCode/pull/4
  - 自然言語での表現と同じような配置でソースコードも表現したい。
  - 分岐後の処理が長くて自然言語と同じような配置にならないとき(関連しているものが離れてしまうとき)、以下のような手段で自然言語と同じような配置になるように整える
    - 分岐判定を関数化。分岐後の長い処理を最後に持ってこれる。
    - 分岐後の長い処理を関数化。条件分岐の各経路での処理がわかりやすくなる。
    - 無限ループ内で条件分岐を実施。長い処理は無限ループをbreakしてから改めて書く。これも分岐後の長い処理を最後に持ってこれる。
    - (今回はサイクルがあるかないかを判定する→ないならnilポインタを返す。あったならサイクル開始地点を探している。サイクル開始点を探す処理が長い。)
  - 分岐判定を関数化か無限ループが好みな気がする。


**無限ループ**
```go
func detectCycle(head *ListNode) *ListNode {
	slow := head
	fast := head
	for {
		if fast == nil || fast.Next == nil {
			return nil
		}
		slow = slow.Next
		fast = fast.Next.Next
		if slow == fast {
			break
		}
	}

	slow1 := head
	slow2 := slow
	for slow1 != slow2 {
		slow1 = slow1.Next
		slow2 = slow2.Next
	}
	return slow1
}
```
- 一旦slow1、slow2としてみた。数字で識別するのが若干違和感だが、スコープが小さいので許容できる？微妙なところ


**衝突判定を関数化**
```go
func detectCycle(head *ListNode) *ListNode {
	collisionNode := collisionNode(head)
	if collisionNode == nil {
		return nil
	}

	node1 := head
	node2 := collisionNode
	for node1 != node2 {
		node1 = node1.Next
		node2 = node2.Next
	}
	return node1
}

func collisionNode(head *ListNode) *ListNode {
	slow := head
	fast := head
	for fast != nil && fast.Next != nil {
		slow = slow.Next
		fast = fast.Next.Next
		if slow == fast {
			return slow
		}
	}
	return nil
}
```
- 見比べてみるとこちらの方が好みかもしれない。こちらの場合は比較対象がないのでslow1, slow2にするのは違和感だったのでnode1, node2とした。

## step3（3回連続で10分以内にpassさせる）


```go
func detectCycle(head *ListNode) *ListNode {
    collisionNode := collisionNode(head)
    if collisionNode == nil{
        return nil
    }

    node1 := head
    node2 := collisionNode
    for node1 != node2{
        node1 = node1.Next
        node2 = node2.Next
    } 
    return node1
}

func collisionNode(head *ListNode) *ListNode{
    slow := head
    fast := head
    for fast != nil && fast.Next != nil{
        slow = slow.Next
        fast = fast.Next.Next
        if slow == fast{
            return slow
        }
    }
    return nil
}
```