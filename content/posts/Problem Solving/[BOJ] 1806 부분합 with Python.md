---
author: ["Jxun-h"]
title: "[BOJ] 1806 부분합 with Python"
date: "2026-12-15 21:31:25+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "투 포인터", "누적 합", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/1806" target="_blank">BOJ 1806 부분합</a>

<br>

### 💡 조건

1.  자연수 수열에서 **연속한 부분합이 S 이상**이 되는 구간을 찾는다.

2.  그중 **가장 짧은 길이**를 출력한다.

3.  불가능하면 0을 출력한다. N은 100,000 미만이다.

4.  **투 포인터, 누적 합 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
10 15
5 1 3 5 10 7 4 9 2 8
```

#### 실행결과 1

```py
2
```

<br>

### ⌨️ 문제 풀이

1.  구간 합을 빠르게 구하려고 **누적 합** 배열을 먼저 만든다.

    ```py
    arr[i] += arr[i-1] + data[i - 1]
    ```

2.  그다음 **시작과 끝 두 포인터**를 움직인다.
    구간 합이 S 이상이면 길이를 기록하고 **시작을 당기고**, 모자라면 **끝을 늘린다.**

    ```py
    if arr[end] - arr[start] >= s:
        ans = min(ans, end - start)
        start += 1
    else:
        end += 1
    ```

3.  수가 모두 **자연수**라 구간을 늘리면 합이 커지고 줄이면 작아진다.
    그래서 포인터를 되돌릴 필요가 없다.

4.  두 포인터가 각각 한 방향으로만 가므로 전체를 한 번 훑는 것으로 끝난다.

5.  끝까지 조건을 만족하지 못하면 0을 출력한다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n, s = map(int, stdin.readline().split())
data = list(map(int, stdin.readline().split()))
arr = [0] * (n + 1)
for i in range(1, n + 1):
    arr[i] += arr[i-1] + data[i - 1]

ans = int(1e9)

start, end = 0, 1
while start != n:
    if arr[end] - arr[start] >= s:
        if end - start < ans:
            ans = end - start
        start += 1
    else:
        if end != n:
            end += 1
        else:
            start += 1

print(ans) if ans != int(1e9) else print(0)
```

<br>

### 💾 느낀점

모든 구간을 확인하면 제곱이 되는데, 수가 자연수라는 조건 덕분에 투 포인터가 통한다.
누적 합을 미리 만들어 두면 구간 합이 뺄셈 한 번이라, 두 기법이 자연스럽게 짝을 이뤘다.
