---
author: ["Jxun-h"]
title: "[BOJ] 16937 두 스티커 with Python"
date: "2026-12-10 09:45:35+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "브루트포스", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/16937" target="_blank">BOJ 16937 두 스티커</a>

<br>

### 💡 조건

1.  H×W 크기의 모눈종이와 스티커 N개가 있다. i번째 스티커의 크기는 R<sub>i</sub>×C<sub>i</sub> 다.

2.  스티커 **두 개**를 격자에 맞춰 붙이되 **겹치면 안 되고**, 접하는 것은 괜찮다.

3.  스티커는 **90도 회전**할 수 있고 종이를 벗어날 수 없다.

4.  두 스티커가 붙여진 **넓이의 최댓값**을 출력한다. 붙일 수 없으면 0이다.

5.  **구현, 브루트포스 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
2 2
2
1 2
2 1
```

#### 실행결과 1

```py
4
```

#### 예제 2

```py
10 9
4
2 3
1 1
5 10
9 11
```

#### 실행결과 2

```py
56
```

#### 예제 3

```py
10 10
3
6 6
7 7
20 5
```

#### 실행결과 3

```py
0
```

<br>

### ⌨️ 문제 풀이

1.  스티커 두 개를 고르는 **모든 쌍**을 보면서, 그 둘을 붙일 수 있는지만 확인하면 된다.

2.  두 스티커를 겹치지 않게 놓는 방법은 **위아래로 쌓거나, 좌우로 나란히 두거나** 둘뿐이다.

    ```py
    if (r1 + r2 <= h and max(c1, c2) <= w) or (max(r1, r2) <= h and c1 + c2 <= w):
    ```

3.  위아래로 쌓으면 **세로는 합, 가로는 둘 중 큰 쪽**이 종이 안에 들어가야 한다. 좌우로 두면 반대다.

4.  각 스티커를 돌릴 수 있으므로 **회전 조합 네 가지**를 모두 확인했다. 그래서 같은 모양의 조건이 네 번 반복된다.

5.  넓이는 회전해도 변하지 않으므로, 놓을 수만 있으면 `r1*c1 + r2*c2` 를 후보로 둔다.

6.  한 쌍도 붙일 수 없으면 처음 값 0이 그대로 출력된다.

<br>

### 🖥 소스 코드

```py
import sys

h, w = map(int, input().split())
n = int(input())
stk = list(list(map(int, sys.stdin.readline().split())) for _ in range(n))

result = 0
for i in range(n):
    for j in range(i + 1, n):
        r1, c1 = stk[i]
        r2, c2 = stk[j]

        if (r1 + r2 <= h and max(c1, c2) <= w) or (max(r1, r2) <= h and c1 + c2 <= w):
            result = max(result, r1*c1 + r2*c2)
        if (c1 + r2 <= h and max(r1, c2) <= w) or (max(c1, r2) <= h and r1 + c2 <= w):
            result = max(result, r1*c1 + r2*c2)
        if (c1 + c2 <= h and max(r1, r2) <= w) or (max(c1, c2) <= h and r1 + r2 <= w):
            result = max(result, r1*c1 + r2*c2)
        if (r1 + c2 <= h and max(c1, r2) <= w) or (max(r1, c2) <= h and c1 + r2 <= w):
            result = max(result, r1*c1 + r2*c2)

print(result)
```

<br>

### 💾 느낀점

회전을 고려하면 경우가 늘어나지만, 결국 "쌓거나 나란히" 두 가지뿐이라는 점이 문제를 단순하게 만들어 줬다.
조건이 네 번 반복되는 모양이라 반복문으로 접을 수도 있었을 텐데, 그대로 펼쳐 둔 쪽이 눈으로 확인하기엔 편했다.
