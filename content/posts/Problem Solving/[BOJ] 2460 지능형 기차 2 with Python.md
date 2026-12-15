---
author: ["Jxun-h"]
title: "[BOJ] 2460 지능형 기차 2 with Python"
date: "2026-12-15 17:45:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/2460" target="_blank">BOJ 2460 지능형 기차 2</a>

<br>

### 💡 조건

1.  1번역부터 10번역까지 운행하는 기차에서, 역마다 **내린 사람 수와 탄 사람 수**가 주어진다.

2.  내릴 사람이 모두 내린 뒤에 탄다.

3.  출발역에서 종착역까지 가는 동안 **기차 안에 사람이 가장 많았을 때의 수**를 출력한다.

4.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
0 32
3 13
28 25
17 5
21 20
11 0
12 12
4 2
0 8
21 0
```

#### 실행결과 1

```py
42
```

<br>

### ⌨️ 문제 풀이

1.  역을 하나씩 처리하면서 현재 인원을 갱신하고, 그때마다 **최댓값을 따로 기억**해 두면 된다.

2.  내린 사람을 먼저 빼고 탄 사람을 더한다. 순서를 바꾸면 중간 인원이 달라진다.

    ```py
    people -= m
    people += p
    ```

3.  출발역에는 내릴 사람이 없고 종착역에서는 더 탈 사람이 없으므로,
    `0 < step < 9` 인 역만 빼기와 더하기를 모두 하고 나머지는 타는 것만 처리했다.

4.  역마다 `result` 와 비교해 더 크면 바꿔 둔다. 역이 10개뿐이라 그대로 돌리면 된다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

people = 0
result = 0

for step in range(10):
    m, p = map(int, stdin.readline().rstrip().split())

    if 0 < step < 9:
        people -= m
        people += p

    else:
        people += p

    if result < people:
        result = people

print(result)
```

<br>

### 💾 느낀점

최댓값을 마지막에 구하려 하면 중간 인원을 모두 저장해야 하는데, 갱신할 때마다 비교하면 변수 하나로 끝난다.
타고 내리는 순서가 결과를 바꾸는 문제라 조건을 먼저 정리하고 코드를 쓰는 편이 빨랐다.
