---
author: ["Jxun-h"]
title: "[BOJ] 1080 행렬 with Python"
date: "2026-12-08 10:02:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "그리디 알고리즘", "브루트포스", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/1080" target="_blank">BOJ 1080 행렬</a>

<br>

### 💡 조건

1.  0과 1로만 이루어진 **행렬 A와 행렬 B** 가 있다.

2.  행렬을 변환하는 연산은 어떤 **3 × 3 크기의 부분 행렬에 있는 모든 원소를 뒤집는 것**이다. (0 → 1, 1 → 0)

3.  행렬 A를 행렬 B로 바꾸는 데 필요한 **연산의 횟수의 최솟값**을 구한다.

4.  첫째 줄에 행렬의 크기 N M이 주어진다. N과 M은 50보다 작거나 같은 자연수이다.

5.  둘째 줄부터 N개의 줄에 행렬 A가, 그다음 N개의 줄에 행렬 B가 주어진다.

6.  A를 B로 바꿀 수 없다면 **-1** 을 출력한다.

7.  **그리디 알고리즘, 브루트포스 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
3 4
0000
0010
0000
1001
1011
1001
```

#### 실행결과 1

```py
2
```

#### 예제 2

```py
3 3
111
111
111
000
000
000
```

#### 실행결과 2

```py
1
```

#### 예제 3

```py
1 1
1
0
```

#### 실행결과 3

```py
-1
```

<br>

### ⌨️ 문제 풀이

1.  **왼쪽 위 칸부터 순서대로 결정**해 나가면 된다.  
    `(0, 0)` 을 바꿀 수 있는 연산은 **왼쪽 위가 `(0, 0)` 인 3 × 3 하나뿐**이기 때문이다.

2.  그러니 `(0, 0)` 이 목표와 다르면 **그 연산을 반드시 한 번 해야** 한다. 선택의 여지가 없다.

3.  그다음 `(0, 1)` 도 마찬가지로 남은 연산 중 하나로만 바꿀 수 있다.  
    이런 식으로 **앞에서부터 확정**해 나가는 것이 그리디다.

4.  코드에서는 중심 좌표 `(i, j)` 를 돌면서 **왼쪽 위 칸 `(i-1, j-1)`** 이 목표와 다른지 본다.

    ```py
    for i in range(1, n - 1):
        for j in range(1, m - 1):
            if arr[i - 1][j - 1] != goal[i - 1][j - 1]:
                change(i, j)
                ans += 1
    ```

5.  `change(i, j)` 는 중심 `(i, j)` 둘레 3 × 3 을 전부 뒤집는다.

    ```py
    arr[x][y] = 1 if arr[x][y] == 0 else 0
    ```

6.  반복 범위가 `1 ~ n-2` 인 이유는 중심을 기준으로 잡았기 때문이다.  
    3 × 3 이 행렬 안에 들어가야 한다.

7.  다 돌고 나면 **더 이상 손댈 수 없는 상태**다. 이때 두 행렬이 같은지 확인한다.

    ```py
    tf = check()
    print(ans) if tf else print(-1)
    ```

8.  같지 않으면 어떤 순서로 해도 만들 수 없다는 뜻이라 -1 이다.

9.  N이나 M이 3보다 작으면 연산을 한 번도 할 수 없다. 그때는 두 행렬이 처음부터 같아야만 0이다.

<br>

### 🖥 소스 코드

```py
from sys import stdin


def change(i, j):
    for x in range(i - 1, i + 2):
        for y in range(j - 1, j + 2):
            arr[x][y] = 1 if arr[x][y] == 0 else 0


def check():
    for i in range(n):
        if arr[i] != goal[i]:
            return False
    return True


n, m = map(int, stdin.readline().split())
arr = []
goal = []

for i in range(n):
    arr.append(list(map(int, list(stdin.readline().rstrip()))))

for i in range(n):
    goal.append(list(map(int, list(stdin.readline().rstrip()))))

ans = 0

for i in range(1, n - 1):
    for j in range(1, m - 1):
        if arr[i - 1][j - 1] != goal[i - 1][j - 1]:
            change(i, j)
            ans += 1

tf = check()

print(ans) if tf else print(-1)
```

<br>

### 💾 느낀점

1.  **"맨 앞 칸을 바꿀 수 있는 연산이 하나뿐"** 이라는 관찰이 전부였다.  
    그 덕분에 선택의 여지가 없어지고 그리디가 성립한다.

2.  연산 순서가 결과에 영향을 주지 않는다는 점도 중요했다.  
    뒤집기는 두 번 하면 원래대로라 순서와 무관하다.

3.  중심 좌표로 반복할지 왼쪽 위 좌표로 반복할지 헷갈렸다.  
    중심으로 잡으니 `change` 함수가 깔끔해지는 대신 바깥 조건이 `i-1, j-1` 이 됐다.

4.  마지막에 전체를 비교해 -1 을 판정하는 구조가 좋았다.  
    중간에 판정하려 했으면 조건이 복잡해졌을 것이다.
