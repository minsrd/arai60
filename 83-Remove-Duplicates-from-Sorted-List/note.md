# 83. Remove Duplicates from Sorted List

## 問題

- https://leetcode.com/problems/remove-duplicates-from-sorted-list/description/

## step1（passさせる）

- 順にSetに入れ、重複を発見したらそのノードを取り除けばよさそう。
- しかし上の方法だとソート済という条件が生かせない。
- ソート済ということは重複は必ず隣り合う場所にある→前後で同じ数字なら取り除けばよい。ポインタだけ持てばよいのでSet分の余計なメモリを使わない。

```go
/**
 * Definition for singly-linked list.
 * type ListNode struct {
 *     Val int
 *     Next *ListNode
 * }
 */
func deleteDuplicates(head *ListNode) *ListNode {
	node := head
	for node != nil && node.Next != nil {
		if node.Next.Val == node.Val {
			node.Next = node.Next.Next
		} else {
			node = node.Next
		}
	}
	return head
}
```

- `if node.Next.Val == node.Val`がリストの順方向ではなく逆方向から比較していることに書きながら若干違和感を感じた。この書き方となった経緯は、コード全体の主役はnode(現在ノード)だが、ノードを取り除く部分については私の脳内で「次のノードがnodeと同じ値ならそのノードを取り除く」のイメージになっており、この部分のみ主役が次のノードになっていたから。
  - しかし読みやすさのためには常に主役をそろえた方がよいかもしれない。「nodeの値と次のノードの値が同じなら、次のノードを取り除く」でも十分理解できる。

## step2（他の人のコードを読み、コードを整える）

- `if node.Next.Val == node.Val`の順序について
  - `if node.Val == node.Next.Val`のコードが多かったが、`if node.Next.Val == node.Val`もいくつかあった。`if node.Val == node.Next.Val`の方がリストの順方向に比較しているという点で自然に見える気がする。
- https://github.com/erutako/leetcode/pull/10/changes
  - headがnilだった場合に早期リターンしている。
    - ポインタは1つ進むか進まないかのどちらかなので、次のノードが存在するという条件で進めていれば、ポインタ自身がnilになることはない。与えられたリスト自身がnilであるという特殊ケースをあらかじめ除いた方が、ループの条件がわかりやすいかも。
- https://github.com/TORUS0818/leetcode/pull/5/changes
  - whileではポインタの存在確認だけして、次のノードに進めるかの判断時に次のノードの存在確認をする方法もある。
    ```python
    while current:
        if current.next and current.val == current.next.val:
    ```
- https://github.com/YukiMichishita/LeetCode/blob/main/83_remove_duplicates_from_sorted_list/step3.py
  - 値が不変の間次に進むポインタと、先行ポインタの値が変わったところで同じ値のノードを捨てて先行ポインタに追いつくポインタの2つを使う方法。変数は1つの方が読みやすいと感じた。
  - https://discord.com/channels/1084280443945353267/1192736784354918470/1200834221292400674
    - やっていることは値が変わるのがどこかを先行ポインタで探して、その中間にある同じ値のポインタを捨てるということ。`値が変わるのがどこかを先行ポインタで探して`の部分をwhile文で探し、変数名をseeking_nextのようにするとわかりやすい。この書き方であれば1つのポインタの解法と同じくらい読みやすい。
    - 元のコードを見たときに、whileに変形した方が見やすいのでは？という感想が出てこなかった。
- https://github.com/hroc135/leetcode/pull/3/changes
  - 再帰でも解けるとのことなので解いてみる。

**再帰**
```go
func deleteDuplicates(head *ListNode) *ListNode {
    if head == nil || head.Next == nil {
        return head
    }

    if head.Val == head.Next.Val {
        head = deleteDuplicates(head.Next)
    } else {
        head.Next = deleteDuplicates(head.Next)
    }
    
    return head
}
```

- https://docs.google.com/document/d/11HV35ADPo9QxJOpJQ24FcZvtvioli770WWdZZDaLOfg/edit?tab=t.0#heading=h.uvguf4c3q02d
  - 再帰の深さには限界がある。
  - 再帰の深さ上限は以下の要素で決まる
    - 言語側の再帰回数制限(Pythonのsys.getrecursionlimit()など)
    - スタックの大きさ
      - Java, CなどはOSスタックの大きさで決まる
      - Goはgoroutineのスタックの上限で決まる(スタック自体は上限の範囲で拡張する)
  - https://github.com/kazukiii/leetcode/pull/22#discussion_r1667746480
    - 「この環境では大丈夫」なコードだと自分の足を打ち抜く可能性があるということ。
    - コードを修正するときに考えるべきことが増えるからか？また環境の変化にも弱くなる。

## step3（3回連続で10分以内にpassさせる）

```go
func deleteDuplicates(head *ListNode) *ListNode {
	node := head
	for node != nil && node.Next != nil {
		if node.Val == node.Next.Val {
			node.Next = node.Next.Next
		} else {
			node = node.Next
		}
	}
	return head
}
```

- 結局一番最初に解いた方法が私には一番しっくり来た。
