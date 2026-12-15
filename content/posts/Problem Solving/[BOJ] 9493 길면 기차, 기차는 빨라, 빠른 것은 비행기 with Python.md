---
author: ["Jxun-h"]
title: "[BOJ] 9493 길면 기차, 기차는 빨라, 빠른 것은 비행기 with Python"
date: "2026-12-15 21:12:05+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/9493" target="_blank">BOJ 9493 길면 기차, 기차는 빨라, 빠른 것은 비행기</a>

<br>

### 💡 조건

1.  거리 **M km**를 속도 **A km/h**인 기차와 **B km/h**인 비행기로 갈 때의 **시간 차**를 구한다.

2.  시간은 **시:분:초** 형식으로 출력하며, 분과 초는 두 자리로 맞춘다.

3.  `0 0 0` 이 나오면 끝난다.

4.  **수학 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
21 70 80
26 65 80
0 0 0
```

#### 실행결과 1

```py
0:02:15
0:04:30
```

<br>

### ⌨️ 문제 풀이

1.  걸리는 시간은 `거리 / 속도` 다. 두 값을 빼면 시간 차가 나온다.

2.  속도를 **초 단위로 바꿔** 두면 결과가 바로 초로 나온다.

    ```py
    m, a, b = m, a / 3600, b / 3600
    tmp = abs(round(m / a - m / b))
    ```

3.  초를 60으로 나눠 분을, 분을 다시 60으로 나눠 시를 구한다.

4.  출력 형식이 두 자리 고정이므로 `{:02}` 로 맞췄다.
    시는 자릿수 제한이 없어 그대로 찍는다.

5.  반올림을 어디서 하느냐에 따라 1초가 달라질 수 있어, **초로 바꾼 뒤 한 번만** 반올림했다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

while 1:
    m, a, b = map(int, stdin.readline().rstrip().split())
    m, a, b = m, a / 3600, b / 3600

    if m == a == b == 0:
        break

    else:
        tmp = abs(round(m / a - m / b))

        h = 0
        m = int(tmp // 60)
        s = int(tmp % 60)

        if m >= 60:
            h = int(m // 60)
            m = int(m % 60)

        print('{}:{:02}:{:02}'.format(h, m, s))
```

<br>

### 💾 느낀점

단위를 초로 통일해 두면 나머지는 60으로 두 번 나누는 일이라 깔끔했다.
출력 자릿수를 맞추는 형식 지정이 이 문제의 실제 난이도였다.
