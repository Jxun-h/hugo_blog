---
author: ["Jxun-h"]
title: "[BOJ] 16283 Farm with Python"
date: "2026-12-15 19:47:15+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/16283" target="_blank">BOJ 16283 Farm</a>

<br>

### 💡 조건

1.  양은 하루에 **a그램**, 염소는 **b그램**을 먹는다.

2.  전체 마리 수 **n**과 하루에 먹은 전체 사료 **w**가 주어진다.

3.  양과 염소가 각각 몇 마리인지 출력한다. 각각 **한 마리 이상**이다.

4.  **해가 없거나 둘 이상이면 -1** 을 출력한다.

5.  **수학 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
3 4 9 32
```

#### 실행결과 1

```py
4 5
```

#### 예제 2

```py
3 4 8 32
```

#### 실행결과 2

```py
-1
```

#### 예제 3

```py
100 100 2 200
```

#### 실행결과 3

```py
1 1
```

<br>

### ⌨️ 문제 풀이

1.  양의 수를 y라 하면 염소는 `n - y` 마리이고, 사료는 **y·a + (n-y)·b = w** 다.

2.  y를 1부터 n-1까지 넣어 보며 식이 맞는 경우를 모았다.

    ```py
    if y * a + (n - y) * b == w:
        arr.append([y, n-y])
    ```

3.  둘 다 한 마리 이상이어야 하므로 y는 1부터 n-1까지만 본다.

4.  모은 답이 **하나가 아니면 -1** 이다.
    a와 b가 같으면 모든 y가 성립해 답이 여러 개가 되는데, 그 경우가 여기서 걸러진다.

5.  식을 풀면 `y = (w - n·b) / (a - b)` 인데, a와 b가 같을 때 나눌 수 없으므로
    결국 같은 경우 처리가 필요하다. 범위가 작아 전부 확인하는 쪽이 간단했다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

a, b, n, w = map(int, stdin.readline().rstrip().split())
arr = []
y = 1

while 1:
    if y == n:
        break
    else:
        if y * a + (n - y) * b == w:
            arr.append([y, n-y])
        y += 1

if len(arr) > 1 or len(arr) == 0:
    print(-1)
else:
    print(' '.join(map(str, arr[0])))
```

<br>

### 💾 느낀점

연립방정식 문제지만 "해가 둘 이상이면 -1"이라는 조건 때문에 식을 바로 푸는 쪽이 오히려 번거롭다.
n이 1,000 이하라 전부 넣어 보고 개수를 세는 방식이 조건을 그대로 옮긴 모양이 됐다.
