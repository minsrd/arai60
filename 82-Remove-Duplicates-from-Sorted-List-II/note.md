# 82. Remove Duplicates from Sorted List II

## 問題

- https://leetcode.com/problems/remove-duplicates-from-sorted-list-ii/description/

## step1（passさせる）

- 83とは違い、重複した値を持つノードは一つ残らず削除する。隣のノードがリストに残すべきノードとして確定できないので、隣を一つずつ調査するのではなく、次にリストに残せるノードを先行調査するのがよさそう。重複がある値のノードは削除すればよい。

```go
/**
 * Definition for singly-linked list.
 * type ListNode struct {
 *     Val int
 *     Next *ListNode
 * }
 */
func deleteDuplicates(head *ListNode) *ListNode {
	dummy := &ListNode{
		Val:  -101,
		Next: head,
	}
	previous := dummy
	current := head

	for current != nil {
		isDuplicated := false
		for current.Next != nil && current.Val == current.Next.Val {
			current = current.Next
			isDuplicated = true
		}
		if !isDuplicated {
			previous.Next = current
			previous = current
		}
		current = current.Next
	}

	previous.Next = nil
	return dummy.Next
}
```


## step2（他の人のコードを読み、コードを整える）

- https://discord.com/channels/1084280443945353267/1195700948786491403/1197102971977211966
  - 以下の2つの方法がある
    - 削除中フラグを使い(a)削除中かつ削除中のValとcurrentのValが同じ、(b)currentとcurrent.NextのValが同じ、の2パターンならcurrentを削除する方法（ノードを一つずつ処理）
    - currentとcurrent.NextのValが同じ間はずっとcurrentを進め続け、一括でそのValを持つノードを削除する方法（Valが同じノードを一括で処理）
  - Step1の方法は後者に近い考え方だが、prev.Nextを最終的なLinkedListと同じノードにしようとしている。prev自体を動かさなければprev.Nextは最終的な答えとは違うノードを一時的に指してもよい。
- https://github.com/hroc135/leetcode/pull/4/changes
  - これもノードを一つずつ処理している。nodeではなくnode.Nextを常に検査しているので、previousやdeleting_numberのような変数を持たなくてよい。
  - dummyのValに-200などを設定すると特別な意味があるようにとらえられる可能性がある。dummyのValは参照されていないので、明示的にValを設定せずintのデフォルト値である0を使い、コードの情報量を少なくするのが読みやすそうだと思った。
- https://github.com/katataku/leetcode/pull/3/changes
  - ループ処理で各ループが次のループへ引き継ぎをしていると考えると、変数の意味が一定しないのは読みづらい。previous.nextに結果として確定したものを入れているのか、次に処理するものを入れているのか
    - step1は結果として確定したものを入れている。この場合previousよりもresultTailなどの変数名の方が結果として返すものだとわかりやすいかも。しかし初期値がdummyなのでちょっと悩ましい。

**ノードを一つずつ処理する方法**
```go
func deleteDuplicates(head *ListNode) *ListNode {
    dummy := &ListNode{
        Next: head,
    }
    previous := dummy
    current := head
    isDeleting := false
    var deletingVal int
    for current != nil {
        if (isDeleting && current.Val == deletingVal) || (current.Next != nil && current.Val == current.Next.Val) {
            isDeleting = true
            deletingVal = current.Val
            previous.Next = current.Next
        } else {
            previous = current
        }
        current = current.Next
    }
    return dummy.Next
}
```

**Valが同じノードを一括で処理する方法**
```go
func deleteDuplicates(head *ListNode) *ListNode {
	dummy := &ListNode{
		Next: head,
	}
	previous := dummy
	current := head
	for current != nil {
		if current.Next == nil || current.Val != current.Next.Val {
			previous = current
			current = current.Next
		} else {
			valToRemove := current.Val
			for current != nil && current.Val == valToRemove {
				current = current.Next
			}
			previous.Next = current
		}
	}
	return dummy.Next
}
```


## step3（3回連続で10分以内にpassさせる）

```go
func deleteDuplicates(head *ListNode) *ListNode {
    dummy := &ListNode{
        Next: head,
    }
    previous := dummy
    current := head
    for current != nil {
        if current.Next != nil && current.Val == current.Next.Val{
            valToRemove := current.Val 
            for current != nil && current.Val == valToRemove {
                current = current.Next
            }
            previous.Next = current
        }else{
            previous = current
            current = current.Next
        }
    }
    return dummy.Next
}
```

