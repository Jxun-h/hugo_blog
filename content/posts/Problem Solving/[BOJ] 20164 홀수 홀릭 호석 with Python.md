---
author: ["Jxun-h"]
title: "[BOJ] 20164 홀수 홀릭 호석 with Python"
date: "2026-12-10 10:10:20+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "브루트포스", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/20164" target="_blank">BOJ 20164 홀수 홀릭 호석</a>

<br>

### 💡 조건

1.  수 N이 주어진다. 한 번의 연산에서 **각 자리의 홀수 개수를 세어 적는다.**

2.  수가 **한 자리면 종료**, **두 자리면 두 수로 나눠 합**, **세 자리 이상이면 임의의 위치에서 셋으로 끊어 합**을 새로운 수로 삼는다.

3.  종료할 때까지 적은 홀수 개수의 **합의 최솟값과 최댓값**을 출력한다.

4.  **구현, 브루트포스 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
514
```

#### 실행결과 1

```py
4 4
```

#### 예제 2

```py
82019
```

#### 실행결과 2

```py
4 5
```

#### 예제 3

```py
999999999
```

#### 실행결과 3

```py
11 18
```

<br>

### ⌨️ 문제 풀이

1.  끊는 위치를 마음대로 고를 수 있으므로 **모든 분할을 다 해 보는** 방식으로 풀었다.

2.  한 번 호출할 때마다 **지금 수의 홀수 자릿수**를 세어 누적한다.

    ```py
    cnt += count_odd(s)
    ```

3.  한 자리가 되면 더 갈 곳이 없으므로 그때의 누적값으로 최솟값과 최댓값을 갱신한다.

4.  두 자리면 분할이 하나뿐이라 바로 다음으로 넘어간다.

5.  세 자리 이상이면 **두 개의 끊는 위치**를 모두 골라 가며 세 조각의 합으로 재귀한다.

    ```py
    for i in range(1, len(s) - 1):
        for j in range(i + 1, len(s)):
            new_n = int(s[:i]) + int(s[i:j]) + int(s[j:])
    ```

6.  합이 금방 작아져서 분할 가능한 자릿수가 빠르게 줄어들기 때문에 경우의 수가 감당할 만하다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

ans = [int(1e9), 0]
n = int(stdin.readline())


def count_odd(s):
    res = 0
    for i in s:
        if int(i) % 2 == 1:
            res += 1
    return res


def solve(n, cnt):
    s = str(n)
    cnt += count_odd(s)

    if len(s) == 1:
        ans[0] = min(ans[0], cnt)
        ans[1] = max(ans[1], cnt)
        return

    if len(s) == 2:
        solve(n // 10 + n % 10, cnt)

    for i in range(1, len(s) - 1):
        for j in range(i + 1, len(s)):
            new_n = int(s[:i]) + int(s[i:j]) + int(s[j:])
            solve(new_n, cnt)


solve(n, 0)
print(*ans)
```

<br>

### 💾 느낀점

분할을 모두 시도해야 하는 문제라 재귀로 짜는 것이 자연스러웠다.
합을 구하면 자릿수가 빠르게 줄어든다는 점 덕분에, 겉보기보다 경우의 수가 많지 않다는 걸 확인하고 안심했다.
