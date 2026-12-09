---
author: ["Jxun-h"]
title: "[BOJ] 10813 공 바꾸기 with Python"
date: "2026-12-09 11:12:10+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/10813" target="_blank">BOJ 10813 공 바꾸기</a>

<br>

### 💡 조건

1.  바구니 N개에 **자기 번호와 같은 번호의 공**이 하나씩 들어 있다.

2.  `i j` 가 주어지면 **i번 바구니와 j번 바구니의 공을 교환**한다.

3.  M번 교환한 뒤 각 바구니의 공 번호를 출력한다.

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
3 1 4 2 5
```

<br>

### ⌨️ 문제 풀이

1.  처음 상태는 1번부터 N번까지 순서대로 들어 있는 리스트다.

2.  교환은 파이썬의 **동시 대입**으로 한 줄이면 된다.

    ```py
    l[a-1], l[b-1] = l[b-1], l[a-1]
    ```

3.  오른쪽이 먼저 전부 계산된 뒤 왼쪽에 대입되므로, 임시 변수가 필요 없다.

4.  이 문법을 쓰지 않으면 한쪽을 먼저 덮어써서 값을 잃어버린다.

5.  번호가 1부터이므로 두 인덱스 모두 1을 뺀다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n, m = map(int, stdin.readline().split())
l = [x for x in range(1, n + 1)]
for _ in range(m):
    a, b = map(int, stdin.readline().split())
    l[a-1], l[b-1] = l[b-1], l[a-1]

print(*l)
```

<br>

### 💾 느낀점

교환은 다른 언어에서 임시 변수를 쓰는 일이 많은데, 파이썬에서는 한 줄이면 된다.
오른쪽이 먼저 평가된다는 규칙 덕분인데, 그 이유를 알고 쓰는 것과 외워서 쓰는 것은 다르다고 생각했다.
