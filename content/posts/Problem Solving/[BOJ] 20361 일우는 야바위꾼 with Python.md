---
author: ["Jxun-h"]
title: "[BOJ] 20361 일우는 야바위꾼 with Python"
date: "2026-12-16 09:02:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "시뮬레이션", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/20361" target="_blank">BOJ 20361 일우는 야바위꾼</a>

<br>

### 💡 조건

1.  컵 **N개** 중 **X번째**에 공이 있다.

2.  두 컵의 위치를 바꾸는 동작을 **K번** 한다. 공은 컵을 따라 움직인다.

3.  마지막에 공이 있는 **컵의 번호**를 출력한다.

4.  **구현, 시뮬레이션 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
3 2 4
1 3
3 2
3 1
2 3
```

#### 실행결과 1

```py
1
```

<br>

### ⌨️ 문제 풀이

1.  컵 배열을 만들어 **공이 있는 자리만 1**로 두고, 바꾸라는 대로 자리를 바꾼다.

    ```py
    arr = [0] * n
    arr[x-1] = 1
    ...
    arr[a - 1], arr[b - 1] = arr[b - 1], arr[a - 1]
    ```

2.  마지막에 1이 있는 위치를 찾아 출력한다.

3.  사실 **공의 위치 하나만** 들고 다녀도 된다.
    바꾸는 두 컵 중 하나가 공의 위치면 다른 쪽으로 옮기면 그만이다.

4.  배열 전체를 두면 마지막에 `index` 로 한 번 더 훑게 된다.

5.  번호가 1부터이므로 인덱스로 쓸 때 1을 뺀다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n, x, k = map(int, stdin.readline().rstrip().split())

arr = [0] * n
arr[x-1] = 1

for step in range(k):
    a, b = map(int, stdin.readline().rstrip().split())
    tmp = arr[a - 1]
    arr[a - 1] = arr[b - 1]
    arr[b - 1] = tmp

print(arr.index(1) + 1)
```

<br>

### 💾 느낀점

동작을 그대로 흉내 내면 되는 문제라, 배열을 통째로 들고 가도 범위 안에서는 충분했다.
공의 위치 하나만 추적하면 메모리도 마지막 탐색도 없어진다는 점은 코드를 다시 보며 눈에 들어왔다.
