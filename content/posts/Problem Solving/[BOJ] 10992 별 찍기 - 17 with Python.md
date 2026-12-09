---
author: ["Jxun-h"]
title: "[BOJ] 10992 별 찍기 - 17 with Python"
date: "2026-12-09 16:50:30+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "문자열", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/10992" target="_blank">BOJ 10992 별 찍기 - 17</a>

<br>

### 💡 조건

1.  첫째 줄에 N이 주어진다. (1 ≤ N ≤ 100)

2.  예제를 보고 규칙을 유추해 별을 찍는다.

3.  첫 줄은 별 하나, 중간 줄은 **양 끝에만 별**, 마지막 줄은 **별 `2N - 1` 개로 가득** 찬다.

4.  각 줄의 왼쪽에는 `N - 줄번호` 만큼의 공백이 들어간다.

5.  **구현, 문자열 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
1
```

#### 실행결과 1

```py
*
```

#### 예제 2

```py
2
```

#### 실행결과 2

```py
 *
***
```

#### 예제 3

```py
3
```

#### 실행결과 3

```py
  *
 * *
*****
```

#### 예제 4

```py
4
```

#### 실행결과 4

```py
   *
  * *
 *   *
*******
```

<br>

### ⌨️ 문제 풀이

1.  10990번의 속 빈 삼각형에 **밑변만 채워진** 모양이다. 그래서 줄을 세 갈래로 나눴다.

2.  마지막 줄의 별 개수는 미리 `stars = n * 2 - 1` 로 구해 둔다.

3.  첫 줄은 별 하나, 마지막 줄은 별로 가득, 그 사이는 양 끝에만 별을 찍는다.

    ```py
    if step == 1:
        print(' ' * (n-1) + '*')
        mid += 2

    elif step == n:
        print('*' * stars)

    else:
        space = ' ' * (n - step)
        print(space + '*' + ' ' * mid + '*')
        mid += 2
    ```

4.  가운데 공백 `mid` 는 마지막 줄에서는 쓰이지 않으므로 그 분기에서만 더하지 않는다.

5.  N이 1이면 첫 줄 조건에 먼저 걸려 별 하나만 찍히고 끝난다.
    `step == 1` 을 `step == n` 보다 앞에 둔 덕분이다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n = int(stdin.readline().rstrip())
stars = n * 2 - 1
mid = -1
for step in range(1, n + 1):
    if step == 1:
        print(' ' * (n-1) + '*')
        mid += 2

    elif step == n:
        print('*' * stars)

    else:
        space = ' ' * (n - step)
        print(space + '*' + ' ' * mid + '*')
        mid += 2
```

<br>

### 💾 느낀점

분기가 셋으로 늘었지만 각 줄이 어떤 모양인지 먼저 정리해 두니 옮겨 적는 일만 남았다.
N이 1일 때 두 조건이 동시에 참이 되는 지점이 있어서, 조건 순서가 그대로 답이 되는 문제였다.
