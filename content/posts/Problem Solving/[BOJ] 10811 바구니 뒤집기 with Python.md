---
author: ["Jxun-h"]
title: "[BOJ] 10811 바구니 뒤집기 with Python"
date: "2026-12-09 11:12:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/10811" target="_blank">BOJ 10811 바구니 뒤집기</a>

<br>

### 💡 조건

1.  바구니 N개가 **1번부터 N번까지** 순서대로 놓여 있다.

2.  `i j` 가 주어지면 **i번째부터 j번째까지의 순서를 역순으로** 만든다.

3.  M번 바꾼 뒤 왼쪽부터 바구니의 번호를 출력한다.

4.  1 ≤ N, M ≤ 100 이다.

5.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
5 4
1 2
3 4
1 4
2 2
```

#### 실행결과 1

```py
3 4 1 2 5
```

<br>

### ⌨️ 문제 풀이

1.  뒤집을 구간을 **잘라 내서 뒤집은 다음 제자리에 다시 넣는다.**

2.  슬라이싱으로 구간을 복사하고 `reverse()` 로 뒤집는다.

    ```py
    temp = l[a-1:b]
    temp.reverse()
    ```

3.  복사본을 뒤집는 것이므로 원본은 아직 그대로다.
    그래서 뒤집은 값을 **한 칸씩 되돌려 써 준다.**

    ```py
    for x in range(a - 1, b):
        l[x] = temp[idx]
        idx += 1
    ```

4.  번호가 1부터 시작하므로 시작 인덱스에서 1을 뺀다.
    끝은 슬라이싱과 `range` 모두 포함하지 않으므로 그대로 둔다.

5.  N과 M이 100 이하라 매번 구간을 복사해도 부담이 없다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n, m = map(int, stdin.readline().split())
l = [x for x in range(1, n + 1)]
for _ in range(m):
    a, b = map(int, stdin.readline().split())
    temp = l[a-1:b]
    temp.reverse()
    idx = 0
    for x in range(a - 1, b):
        l[x] = temp[idx]
        idx += 1

print(*l)
```

<br>

### 💾 느낀점

슬라이스를 뒤집는 것만으로는 원본이 바뀌지 않는다는 점이 이 코드의 출발점이었다.
복사본을 만들고 되돌려 쓰는 과정을 거치면서, 파이썬의 슬라이싱이 **복사**라는 사실을 다시 확인했다.
