---
author: ["Jxun-h"]
title: "[BOJ] 2108 통계학 with Python"
date: "2026-12-09 08:40:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "정렬", "수학", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/2108" target="_blank">BOJ 2108 통계학</a>

<br>

### 💡 조건

1.  N개의 수에 대해 **산술평균 · 중앙값 · 최빈값 · 범위**를 차례로 출력한다.

2.  산술평균은 **소수점 이하 첫째 자리에서 반올림**한다.

3.  최빈값이 여러 개이면 **두 번째로 작은 값**을 출력한다.

4.  N은 500,000 이하의 **홀수**이고, 각 수의 절댓값은 4,000을 넘지 않는다.

5.  **정렬, 수학 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
5
1
3
8
-2
2
```

#### 실행결과 1

```py
2
2
1
10
```

#### 예제 2

```py
1
4000
```

#### 실행결과 2

```py
4000
4000
4000
0
```

#### 예제 3

```py
5
-1
-2
-3
-1
-2
```

#### 실행결과 3

```py
-2
-2
-1
2
```

#### 예제 4

```py
3
0
0
-1
```

#### 실행결과 4

```py
0
0
0
1
```

<br>

### ⌨️ 문제 풀이

1.  정렬해 두면 **중앙값은 가운데 원소**, **범위는 마지막 - 처음**으로 바로 나온다.

2.  평균은 `round(sum(arr) / n)` 이다.
    N이 홀수이면 평균이 **정확히 .5로 떨어지는 경우가 없어서**(합이 정수인데 n이 홀수라 불가능)
    반올림 방식의 차이를 신경 쓸 필요가 없다.

3.  최빈값은 `Counter` 로 센다. `most_common()` 의 첫 항목이 **가장 많이 나온 개수**이므로,
    그 개수와 같은 값들만 모은다.

    ```py
    for a, b in list(Counter(arr).most_common()):
        if temp == 0:
            temp = (a, b)
            cnt.add((a, b))

        if temp[1] == b:
            cnt.add((a, b))
    ```

4.  모은 값이 하나면 그 값을, 여럿이면 정렬해서 **두 번째**를 출력한다.

    ```py
    print(cnt[0][0] if len(cnt) == 1 else cnt[1][0])
    ```

5.  N이 50만이어도 정렬과 세기가 전부라 0.3초 안쪽이었다.

<br>

### 🖥 소스 코드

```py
from sys import stdin
import statistics
from collections import Counter

arr = []
n = int(stdin.readline())
for _ in range(n):
    arr.append(int(stdin.readline()))

arr.sort()
print(round(sum(arr) / n))
print(statistics.median(arr))

cnt = set()
temp = 0
for a, b in list(Counter(arr).most_common()):
    if temp == 0:
        temp = (a, b)
        cnt.add((a, b))

    if temp[1] == b:
        cnt.add((a, b))

cnt = sorted(list(cnt))
print(cnt[0][0] if len(cnt) == 1 else cnt[1][0])
print(max(arr) - min(arr))
```

<br>

### 💾 느낀점

네 가지를 각각 구하면 되는 문제인데 **최빈값의 단서 조항** 하나가 난이도를 올린다.
"여러 개면 두 번째로 작은 값"을 빠뜨리면 예제부터 틀리게 된다.
