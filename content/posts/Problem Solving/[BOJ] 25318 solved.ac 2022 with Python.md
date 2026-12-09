---
author: ["Jxun-h"]
title: "[BOJ] 25318 solved.ac 2022 with Python"
date: "2026-12-09 10:47:15+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "문자열", "수학", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/25318" target="_blank">BOJ 25318 solved.ac 2022</a>

<br>

### 💡 조건

1.  난이도 의견 N개가 **제출 시각 순서**로 주어진다.

2.  각 의견의 가중치는 `max(0.5 ** ((t_N - t_i) / 365일), 0.9 ** (N - i))` 다.

3.  난이도는 이 가중치로 구한 **가중평균을 소수점 첫째 자리에서 반올림**한 정수다.

4.  의견이 하나도 없으면 난이도는 0이다.

5.  **문자열, 수학 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
2
2019/07/03 03:43:21 24
2021/10/14 10:12:31 18
```

#### 실행결과 1

```py
21
```

#### 예제 2

```py
3
2020/08/01 22:41:52 24
2020/08/02 09:20:19 26
2020/08/15 15:17:53 24
```

#### 실행결과 2

```py
25
```

#### 예제 3

```py
0
```

#### 실행결과 3

```py
0
```

<br>

### ⌨️ 문제 풀이

1.  시각이 `2022/08/15 12:00:00` 같은 문자열로 오므로 **`datetime` 으로 바꿔** 둔다.
    그래야 뺄셈으로 간격을 구할 수 있다.

    ```py
    time_data = datetime.datetime.strptime(date_string, "%Y/%m/%d %H:%M:%S")
    ```

2.  가장 최근 의견은 마지막 줄이므로, 그것과의 차이를 잰다.
    `timedelta` 는 날짜와 초가 나뉘어 있어 **둘을 합쳐 초로** 만든 뒤 연 단위로 바꾼다.

    ```py
    temp = (data.days * 1440 * 60 + data.seconds) / (1440 * 60) / 365
    ```

3.  가중치는 **두 값 중 큰 쪽**이다.
    시간이 오래됐어도 순서가 뒤쪽이면 가중치가 덜 깎이도록 하는 장치다.

    ```py
    res = max(0.5 ** temp, 0.9 ** (n - (i + 1)))
    ```

4.  분모에는 가중치를, 분자에는 가중치 곱하기 난이도를 더해 나간다.

5.  마지막에 나누고 `round` 로 정수를 만들어 출력한다.

6.  인덱스가 0부터 시작하므로 수식의 `N - i` 는 코드에서 `n - (i + 1)` 이 된다.

<br>

### 🖥 소스 코드

```py
from sys import stdin
import datetime

answer = 0
n = int(stdin.readline())
time_table = []

for _ in range(n):
    ymd, hms, point = stdin.readline().rstrip().split()
    date_string = ymd + ' ' + hms
    time_data = datetime.datetime.strptime(date_string, "%Y/%m/%d %H:%M:%S")
    time_table.append((time_data, int(point)))


bottom, top = 0, 0
for i in range(n):
    data = time_table[n - 1][0] - time_table[i][0]
    temp = (data.days * 1440 * 60 + data.seconds) / (1440 * 60) / 365
    res = max(0.5 ** temp, 0.9 ** (n - (i + 1)))
    bottom += res
    top += res * time_table[i][1]

if n != 0:
    print(round(top / bottom))
else:
    print(0)
```

<br>

### 💾 느낀점

식이 그대로 주어진 문제라 어려운 부분은 **시간을 연 단위로 바꾸는 과정**이었다.
`timedelta` 가 일과 초를 따로 들고 있다는 걸 모르면 간격이 엉뚱하게 나오는데, 이번에 그 구조를 확실히 보게 됐다.
