---
author: ["Jxun-h"]
title: "[BOJ] 10810 공 넣기 with Python"
date: "2026-12-09 11:07:35+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/10810" target="_blank">BOJ 10810 공 넣기</a>

<br>

### 💡 조건

1.  바구니 N개가 있고 처음에는 모두 비어 있다.

2.  `i j k` 가 주어지면 **i번부터 j번 바구니까지** k번 공을 넣는다.
    이미 공이 있으면 **빼고 새로 넣는다.**

3.  M번의 작업이 끝난 뒤 각 바구니의 공 번호를 출력한다.

4.  공이 없는 바구니는 0을 출력한다.

5.  1 ≤ N, M ≤ 100 이다.

6.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
5 4
1 2 3
3 4 4
1 4 1
2 2 2
```

#### 실행결과 1

```py
1 2 1 1 0
```

<br>

### ⌨️ 문제 풀이

1.  바구니를 0으로 채운 리스트로 만든다.
    **0이 "비어 있음"을 뜻하므로** 출력할 때 따로 바꿀 것이 없다.

    ```py
    l = [0 for _ in range(n)]
    ```

2.  "있으면 빼고 새로 넣는다"는 말은 결국 **덮어쓰기**다.
    그래서 조건을 볼 필요 없이 값을 그대로 대입한다.

    ```py
    for i in range(a-1, b):
        l[i] = c
    ```

3.  문제의 번호는 1부터 시작하고 리스트 인덱스는 0부터이므로, 시작에서 1을 뺀다.
    끝은 `range` 가 포함하지 않으므로 그대로 둔다.

4.  N과 M이 100 이하라 모든 작업을 그대로 따라 해도 1만 번 정도다.

5.  마지막에 리스트를 펼쳐 공백으로 구분해 출력한다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n, m = map(int, stdin.readline().split())
l = [0 for _ in range(n)]
for _ in range(1, m + 1):
    a, b, c = map(int, stdin.readline().split())
    for i in range(a-1, b):
        l[i] = c

print(*l)
```

<br>

### 💾 느낀점

초기값 0이 "빈 바구니"와 같은 의미라서 출력 처리가 통째로 사라진 점이 깔끔했다.
1부터 세는 번호를 0부터 세는 인덱스로 바꾸는 부분만 조심하면 되는 문제였다.
