---
author: ["Jxun-h"]
title: "[BOJ] 5670 휴대폰 자판 with Python"
date: "2026-12-09 10:16:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "문자열", "트라이", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/5670" target="_blank">BOJ 5670 휴대폰 자판</a>

<br>

### 💡 조건

1.  사전에 있는 단어를 입력할 때, **다음에 올 글자가 하나뿐이면** 자동으로 입력된다.

2.  단, **첫 글자는 항상 직접 눌러야** 한다.

3.  사전의 모든 단어를 입력하는 데 필요한 **버튼 누름 횟수의 평균**을 구한다.

4.  입력은 여러 테스트 케이스로 이루어지고 **끝을 알리는 표시가 없다.**

5.  평균은 소수점 둘째 자리까지 출력한다.

6.  **문자열, 트라이 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
4
hello
hell
heaven
goodbye
3
hi
he
h
7
structure
structures
ride
riders
stress
solstice
ridiculous
```

#### 실행결과 1

```py
2.00
1.67
2.71
```

<br>

### ⌨️ 문제 풀이

1.  "다음 글자가 하나뿐인가"는 접두사를 공유하는 구조를 봐야 알 수 있다.
    그래서 **트라이**를 만든다.

2.  `Node` 는 글자와 자식 사전, 그리고 **그 노드를 지나간 단어 수** `count` 를 갖는다.
    단어를 넣으면서 지나가는 노드마다 `count` 를 1씩 올린다.

    ```py
    cur.child[ch] = Node(ch)
    cur = cur.child[ch]
    cur.count += 1
    ```

3.  단어가 끝나는 자리에는 `*` 를 넣어 **여기서 끝나는 단어가 있다**는 표시를 남긴다.
    이 표시가 있으면 자식이 하나여도 계속 칠지 멈출지 사용자가 정해야 한다.

4.  버튼을 눌러야 하는 자리는 **갈림길**이다.
    자식이 둘 이상이거나(끝 표시 `*` 도 하나로 센다), 뿌리(`l == 0`)인 경우다.

    ```py
    if len(cur.child) > 1 or l == 0:
        for c in cur.child:
            if c != '*':
                cnt += cur.child[c].count
    ```

5.  그 자리를 지나는 단어 수만큼 누름이 필요하므로, 자식의 `count` 를 더한다.
    뿌리를 포함시킨 것이 "첫 글자는 반드시 누른다"는 조건이다.

6.  트라이 전체를 재귀로 돌며 더하고, 단어 수로 나누면 평균이 된다.

7.  테스트 케이스의 끝을 알리는 표시가 없으므로 **읽기가 실패할 때까지** 돌리고 예외로 빠져나간다.

    ```py
    try:
        while True:
            ...
    except:
        exit(0)
    ```

<br>

### 🖥 소스 코드

```py
from sys import stdin


class Node:
    def __init__(self, key, count=0):
        self.key = key
        self.child = {}
        self.count = count


class Trie:
    def __init__(self):
        self.head = Node(None)

    def insert(self, word):
        cur = self.head

        for ch in word:
            if ch not in cur.child:
                cur.child[ch] = Node(ch)
            cur = cur.child[ch]
            cur.count += 1
        cur.child['*'] = True


def find_click(l, cur):
    global cnt

    if len(cur.child) > 1 or l == 0:
        for c in cur.child:
            if c != '*':
                cnt += cur.child[c].count

    for c in cur.child:
        if c != '*':
            find_click(l+1, cur.child[c])


try:
    while True:
        n = int(stdin.readline())
        trie = Trie()
        cnt = 0

        for _ in range(n):
            trie.insert(stdin.readline().strip('\n'))

        find_click(0, trie.head)
        print("{:,.2f}".format(round((cnt / n), 2)))
except:
    exit(0)
```

<br>

### 💾 느낀점

"자동으로 입력된다"는 설명을 트라이의 갈림길로 바꿔 읽고 나니 문제가 간단해졌다.
노드마다 지나간 단어 수를 세어 두면 단어를 다시 훑지 않고도 전체 누름 횟수를 한 번에 더할 수 있다는 점이 좋았다.
