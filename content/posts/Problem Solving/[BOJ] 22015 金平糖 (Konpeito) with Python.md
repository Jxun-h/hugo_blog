---
author: ["Jxun-h"]
title: "[BOJ] 22015 金平糖 (Konpeito) with Python"
date: "2026-12-18 09:58:05+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "사칙연산", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/22015" target="_blank">BOJ 22015 金平糖 (Konpeito)</a>

<br>

### 💡 조건

1.  세 사람이 먹은 별사탕의 개수 **A, B, C** (1 ≤ A, B, C ≤ 100)가 주어진다.

2.  세 사람이 먹은 개수를 모두 같게 만들기 위해 **추가로 먹어야 하는 별사탕의 최소 총 개수**를 출력한다.

3.  **수학, 사칙연산 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
4 6 9
```

#### 실행결과 1

```py
8
```

#### 예제 2

```py
35 35 35
```

#### 실행결과 2

```py
0
```

<br>

### ⌨️ 문제 풀이

1.  이미 먹은 개수를 줄일 수는 없으므로 세 사람 중 **가장 많이 먹은 개수**에 나머지 두 사람을 맞추는 것이 최소다.

2.  세 수를 리스트 `arr` 에 받아 `arr.sort()` 로 오름차순 정렬한다.

3.  최댓값인 `arr[-1]` 과 나머지 두 값 `arr[0]`, `arr[1]` 의 차이를 `res` 에 더해 출력한다.

    ```py
    for i in range(2):
        res += (arr[-1] - arr[i])
    print(res)
    ```

<br>

### 🖥 소스 코드

```py
from sys import stdin
arr = list(map(int, stdin.readline().split()))
arr.sort()
res = 0
for i in range(2):
    res += (arr[-1] - arr[i])
print(res)
```

<br>

### 💾 느낀점

가장 많이 먹은 사람에게 나머지 둘을 맞추면 된다는 점만 잡으면 바로 식으로 옮길 수 있었다.
정렬해서 `arr[-1]` 을 기준으로 차이를 더하는 방식이 읽기 쉬웠다.
