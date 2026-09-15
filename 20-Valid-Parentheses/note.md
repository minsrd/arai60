# 20. Valid Parentheses

## 問題
- https://leetcode.com/problems/valid-parentheses/description/

## step1（passさせる）

- stackに積んでペアを解消していけばよい。

```go
func isValid(s string) bool {
	pair := map[rune]rune{')': '(', ']': '[', '}': '{'}
	stack := []rune{}
	for _, r := range s {
		if len(stack) > 0 && pair[r] == stack[len(stack)-1] {
			stack = stack[:len(stack)-1]
		} else {
			stack = append(stack, r)
		}
	}
	if len(stack) == 0 {
		return true
	}
	return false
}
```


## step2（他の人のコードを読み、コードを整える）

- https://github.com/colorbox/leetcode/pull/4
  - 検査している文字が閉じ括弧の場合はstack先頭がペアになっているかを検査し、開き括弧の場合はstackに積んでいる。
  - 開き括弧か閉じ括弧かを判定しているので、対応の取れないペアが現れた時点で早期リターンできる。
- https://github.com/SanakoMeine/leetcode/pull/7
  - stackに番兵を置けばlen(stack)>0の確認不要。
- https://discord.com/channels/1084280443945353267/1225849404037009609/1231648833914802267
  - sに括弧以外の文字列が入っていた場合はどういう挙動をするのが好ましいのかを考えて機能を提供するのがエンジニアリング。
    - 文章の形式チェックをするような文脈で使われるなら、検査したいのは括弧の順序だけだろうから括弧以外は無視して括弧の順序だけをチェックするのが良いかも。
      - その場合Step1は括弧以外の文字をstackに積んでいるので適応できない。stackに積む前に開きかっこかどうかを検査する必要がある。


```go
func isValid(s string) bool {
	const sentinel rune = -1
	pairs := map[rune]rune{'(': ')', '{': '}', '[': ']'}
	closes := []rune{')', '}', ']'}
	stack := []rune{sentinel}
	for _, r := range s {
		if _, ok := pairs[r]; ok {
			stack = append(stack, r)
			continue
		}
		if !slices.Contains(closes, r) {
			continue
		}
		if r == pairs[stack[len(stack)-1]] {
			stack = stack[:len(stack)-1]
			continue
		}
		return false
	}
	return len(stack) == 1
}
```

- 括弧以外の文字列を無視するようにした。pairsとclosesの2か所で閉じ括弧を管理する必要があり、括弧の種類を増やしたいときなどの保守性が悪いかも。

## step3（3回連続で10分以内にpassさせる）

```go
func isValid(s string) bool {
	pairs := map[rune]rune{'(': ')', '{': '}', '[': ']'}
	stack := []rune{}

	for _, r := range s {
		if _, ok := pairs[r]; ok {
			stack = append(stack, r)
			continue
		}
		if len(stack) == 0 || r != pairs[stack[len(stack)-1]] {
			return false
		}
		stack = stack[:len(stack)-1]
	}
	return len(stack) == 0
}
```


