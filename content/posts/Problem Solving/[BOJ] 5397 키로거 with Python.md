---
author: ["Jxun-h"]
title: "[BOJ] 5397 키로거 with Python"
date: "2026-12-15 22:03:35+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "스택", "덱", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/5397" target="_blank">BOJ 5397 키로거</a>

<br>

### 💡 조건

1.  키로그에는 입력한 문자와 **특수 키**가 섞여 있다.
    `<` 는 왼쪽 이동, `>` 는 오른쪽 이동, `-` 는 백스페이스다.

2.  최종적으로 입력된 **비밀번호**를 출력한다.

3.  **스택, 덱 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
2
<<BP<A>>Cd-
ThIsIsS3Cr3t
```

#### 실행결과 1

```py
BAPC
ThIsIsS3Cr3t
```

<br>

### ⌨️ 문제 풀이

1.  커서를 기준으로 **왼쪽 스택**과 **오른쪽 스택** 두 개를 둔다.

2.  글자를 입력하면 왼쪽에 쌓고, **커서 이동은 한쪽에서 꺼내 다른 쪽에 넣는** 것으로 처리한다.

    ```py
    if s == '>':
        if right:
            left.append(right.pop())
    elif s == '<':
        if left:
            right.append(left.pop())
    ```

3.  백스페이스는 왼쪽 스택에서 하나 꺼내면 된다.

4.  커서가 양 끝에 있으면 이동과 삭제가 **아무 일도 하지 않는다.** 조건으로 막아 두었다.

5.  마지막에 왼쪽 스택 + 뒤집은 오른쪽 스택이 결과다.

6.  문자열을 직접 자르고 붙이면 느린데, 스택 두 개로 하면 각 연산이 상수 시간이다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

for _ in range(int(stdin.readline())):
    string = stdin.readline().rstrip()
    left, right = [], []

    for s in string:
        if s == '>':
            if right:
                left.append(right.pop())

        elif s == '<':
            if left:
                right.append(left.pop())

        elif s == '-':
            if left:
                left.pop()

        else:
            left.append(s)

    print(''.join(left + list(reversed(right))))
```

<br>

### 💾 느낀점

커서를 기준으로 스택 두 개를 두는 구조가 떠오르기까지가 이 문제의 전부였다.
문자열을 직접 조작하는 대신 자료구조로 옮기면 모든 연산이 한 번에 끝난다는 점이 분명했다.
