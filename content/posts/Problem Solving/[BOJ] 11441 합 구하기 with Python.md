---
author: ["Jxun-h"]
title: "[BOJ] 11441 합 구하기 with Python"
date: "2026-12-15 22:17:25+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "누적 합", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/11441" target="_blank">BOJ 11441 합 구하기</a>

<br>

### 💡 조건

1.  수 N개가 주어지고, **구간 [i, j]의 합**을 묻는 질의가 M개 들어온다.

2.  각 질의의 답을 출력한다. N과 M은 100,000 이하다.

3.  **누적 합 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
5
10 20 30 40 50
5
1 3
2 4
3 5
1 5
4 4
```

#### 실행결과 1

```py
60
90
120
150
40
```

#### 예제 2

```py
3
1 0 -1
6
1 1
2 2
3 3
1 2
2 3
1 3
```

#### 실행결과 2

```py
1
0
-1
1
-1
0
```

<br>

### ⌨️ 문제 풀이

1.  질의마다 구간을 더하면 N × M이 되어 느리다. **누적 합**을 미리 만든다.

    ```py
    for i in range(2, n):
        dp[i] = dp[i - 1] + arr[i]
    ```

2.  구간 합은 **누적 합의 차이**로 구한다.

    ```py
    print(dp[y - 1] - dp[x - 2])
    ```

3.  시작이 1이면 뺄 것이 없으므로 따로 처리했다.
    누적 합 배열 앞에 0을 하나 넣어 두면 그 분기도 사라진다.

4.  값이 바뀌지 않으므로 세그먼트 트리까지 쓸 필요가 없다.

5.  질의가 10만 개라 입력을 `sys.stdin` 으로 읽는다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n = int(stdin.readline().strip())
arr = list(map(int, stdin.readline().split()))

dp = [0 for _ in range(n)]
dp[0], dp[1] = arr[0], sum(arr[:2])

for i in range(2, n):
    dp[i] = dp[i - 1] + arr[i]


m = int(stdin.readline().strip())

for _ in range(m):
    x, y = map(int, stdin.readline().split())

    if x == 1:
        print(dp[y - 1])
    else:
        print(dp[y - 1] - dp[x - 2])
```

<br>

### 💾 느낀점

값이 바뀌지 않는 구간 합은 누적 합으로 충분하다는 점을 확인하는 문제였다.
배열 앞에 0을 하나 두는 관행이 왜 편한지도 이 코드의 분기를 보면 분명해진다.
