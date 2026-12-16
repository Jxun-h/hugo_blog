---
author: ["Jxun-h"]
title: "[BOJ] 20364 부동산 다툼 with Python"
date: "2026-12-16 09:02:05+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "트리", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/20364" target="_blank">BOJ 20364 부동산 다툼</a>

<br>

### 💡 조건

1.  이진 트리 모양의 땅에서 **번호 K의 부모는 K // 2** 다.

2.  오리가 땅 K를 차지하려 할 때, **조상 중 이미 차지된 땅**이 있으면 그 번호를 출력한다.

3.  없으면 0을 출력하고 그 땅을 차지한다.

4.  **트리, 구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
6 4
3
5
6
2
```

#### 실행결과 1

```py
0
0
3
0
```

<br>

### ⌨️ 문제 풀이

1.  번호만으로 조상을 따라갈 수 있다. **2로 나누기를 반복**하면 루트까지 올라간다.

    ```py
    while temp != 1:
        if not arr[temp]:
            meet_land = temp
        temp //= 2
    ```

2.  올라가는 길에 **이미 차지된 땅**이 있으면 기록해 둔다.

3.  여러 개를 만나면 **가장 위쪽(마지막으로 만난 것)** 이 남는다.
    루트에 가까운 쪽이 먼저 막는 땅이기 때문이다.

4.  하나도 없으면 그 땅을 차지하고 0을 출력한다.

5.  트리를 만들지 않아도 **번호 계산만으로** 끝나고, 깊이가 로그라 빠르다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n, q = map(int, stdin.readline().split())

arr = [1 for _ in range(n + 1)]

for i in range(q):
    k = int(stdin.readline())
    meet_land = 0
    temp = k

    while temp != 1:
        if not arr[temp]:
            meet_land = temp

        temp //= 2

    if meet_land == 0:
        arr[k] = 0

    print(meet_land)
```

<br>

### 💾 느낀점

번호가 곧 트리 구조라서 자료구조를 만들 필요가 없다는 점이 이 문제의 핵심이었다.
조상을 여러 개 만났을 때 어느 쪽을 답으로 삼아야 하는지가 유일하게 생각할 거리였다.
