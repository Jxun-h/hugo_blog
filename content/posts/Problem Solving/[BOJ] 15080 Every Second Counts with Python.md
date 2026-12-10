---
author: ["Jxun-h"]
title: "[BOJ] 15080 Every Second Counts with Python"
date: "2026-12-10 09:18:35+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "수학", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/15080" target="_blank">BOJ 15080 Every Second Counts</a>

<br>

### 💡 조건

1.  첫 줄에 택시 승차 시각, 둘째 줄에 하차 시각이 `hh:mm:ss` 형식으로 주어진다.

2.  24시간제이며, **자정을 넘긴 경우 하차 시각이 승차 시각보다 작을 수** 있다.

3.  두 시각 사이의 **초 단위 시간**을 출력한다.

4.  24시간 이상 걸리는 승차는 없다.

5.  **구현, 수학 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
10 : 0 : 0
11 : 0 : 0
```

#### 실행결과 1

```py
3600
```

#### 예제 2

```py
13 : 30 : 52
13 : 31 : 7
```

#### 실행결과 2

```py
15
```

#### 예제 3

```py
23 : 0 : 0
1 : 30 : 0
```

#### 실행결과 3

```py
9000
```

<br>

### ⌨️ 문제 풀이

1.  두 시각을 **초로 환산해 빼면** 된다. 시는 3600, 분은 60을 곱한다.

2.  두 줄을 같은 방식으로 처리하려고, 한 번의 반복 안에서 값을 모으고 첫 줄이 끝나면 다른 변수로 옮겨 두었다.

    ```py
    if c == 0:
        t2 = t1
        t1 = 0
    ```

3.  하차 시각이 더 작으면 자정을 넘긴 것이므로 **하루치 초(86,400)** 를 더한다.

    ```py
    if t1 < t2:
        print(t1 - t2 + 3600 * 24)
    ```

4.  24시간 이상인 승차가 없으므로 하루를 한 번만 더하면 충분하다.

5.  콜론으로 구분된 입력이라 `split(':')` 로 세 조각을 얻고, 자리마다 곱할 값을 달리했다.

<br>

### 🖥 소스 코드

```py
from sys import stdin
import datetime

t1, t2 = 0, 0

for c in range(2):
    data = stdin.readline().rstrip().split(':')
    for i in range(len(data)):
        if i == 0:
            t1 += int(data[i]) * 3600
        elif i == 1:
            t1 += int(data[i]) * 60
        else:
            t1 += int(data[i])

    if c == 0:
        t2 = t1
        t1 = 0
    else:
        if t1 < t2:
            print(t1 - t2 + 3600 * 24)
        else:
            print(t1 - t2)
```

<br>

### 💾 느낀점

시각 차이를 구하는 문제는 결국 초 단위로 바꾸는 것이 전부인데, 자정을 넘기는 경우만 한 번 더 생각하면 됐다.
두 줄을 같은 반복으로 처리하려다 변수를 옮기는 과정이 생겼는데, 함수로 빼는 편이 더 읽기 좋았을 것 같다.
