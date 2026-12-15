---
author: ["Jxun-h"]
title: "[BOJ] 14921 용액 합성하기 with Python"
date: "2026-12-15 22:22:30+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "투 포인터", "이분 탐색", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/14921" target="_blank">BOJ 14921 용액 합성하기</a>

<br>

### 💡 조건

1.  용액의 특성값이 **정렬된 상태**로 주어진다.

2.  **두 용액을 섞어** 특성값이 **0에 가장 가까운** 값을 만든다.

3.  그 값을 출력한다.

4.  **투 포인터, 이분 탐색 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
5
-101 -3 -1 5 93
```

#### 실행결과 1

```py
2
```

#### 예제 2

```py
2
-100000 -99999
```

#### 실행결과 2

```py
-199999
```

#### 예제 3

```py
7
-698 -332 -123 54 531 535 699
```

#### 실행결과 3

```py
1
```

<br>

### ⌨️ 문제 풀이

1.  정렬돼 있으므로 **양 끝에서 좁혀 오는** 투 포인터를 쓴다.

2.  두 값의 합이 **음수면 왼쪽을 오른쪽으로**, **양수면 오른쪽을 왼쪽으로** 옮긴다.

    ```py
    if temp < 0:
        s += 1
    elif temp > 0:
        e -= 1
    else:
        break
    ```

3.  옮길 때마다 **절댓값이 더 작은 합**을 기록해 둔다.

4.  합이 정확히 0이면 더 볼 필요가 없으므로 멈춘다.

5.  모든 쌍을 확인하면 제곱인데, 정렬 덕분에 한 번 훑는 것으로 끝난다.

6.  각 값마다 "더해서 0에 가까운 짝"을 이분 탐색으로 찾아도 된다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n = int(stdin.readline())
arr = list(map(int, stdin.readline().split()))
s, e = 0, n - 1
res = 1e9

while s < e:
    temp = arr[s] + arr[e]
    if abs(temp) < abs(res):
        res = temp

    if temp < 0:
        s += 1
    elif temp > 0:
        e -= 1
    else:
        break

print(res)
```

<br>

### 💾 느낀점

정렬된 배열에서 합을 맞추는 문제는 양 끝 투 포인터가 거의 정석이라는 걸 다시 확인했다.
합의 부호에 따라 어느 쪽을 움직일지가 정해진다는 점이 이 방법이 통하는 이유였다.
