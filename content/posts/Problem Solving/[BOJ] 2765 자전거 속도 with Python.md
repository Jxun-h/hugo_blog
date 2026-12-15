---
author: ["Jxun-h"]
title: "[BOJ] 2765 자전거 속도 with Python"
date: "2026-12-15 20:25:10+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/2765" target="_blank">BOJ 2765 자전거 속도</a>

<br>

### 💡 조건

1.  바퀴의 **지름(인치)**, **회전수**, **걸린 시간(초)** 이 주어진다.

2.  **이동 거리(마일)** 와 **평균 속도(마일/시)** 를 소수점 둘째 자리까지 출력한다.

3.  출력 형식은 `Trip #N: 거리 속도` 다.

4.  회전수가 0이면 입력이 끝난다.

5.  **수학 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
26 1000 5
27.25 873234 3000
26 0 1000
```

#### 실행결과 1

```py
Trip #1: 1.29 928.20
Trip #2: 1179.86 1415.84
```

<br>

### ⌨️ 문제 풀이

1.  한 바퀴에 나아가는 거리는 **원의 둘레 = π × 지름** 이다.
    회전수를 곱하면 총 거리가 인치 단위로 나온다.

2.  1마일은 **63,360인치**(5,280피트 × 12)이므로 그 값으로 나눠 마일로 바꾼다.

    ```py
    distance = '%.2f' % ((r * pi * cycle) / 63360)
    ```

3.  평균 속도는 거리를 시간으로 나눈 값인데, 시간이 **초**라 시간당으로 바꾸려면 3,600을 곱한다.

    ```py
    mph = '%.2f' % (((r * pi * cycle) / 63360) / time * 3600)
    ```

4.  단위 변환이 두 번 들어가므로, **인치 → 마일**과 **초 → 시간**을 분리해 적는 것이 덜 헷갈린다.

5.  회전수가 0인 줄은 출력하지 않고 멈춘다.

<br>

### 🖥 소스 코드

```py
from sys import stdin
from math import pi

n = 1
while True:
    r, cycle, time = map(float, stdin.readline().rstrip().split())

    if cycle == 0:
        break
    else:
        distance = '%.2f' % ((r * pi * cycle) / 63360)
        mph = '%.2f' % (((r * pi * cycle) / 63360) / time * 3600)
        print('Trip #{}: {} {}'.format(n, distance, mph))
        n += 1
```

<br>

### 💾 느낀점

단위 변환이 겹쳐 있는 문제라 숫자보다 단위를 먼저 정리하는 것이 빨랐다.
63,360이라는 값을 어디서 왔는지 알고 쓰면 실수했을 때 바로 눈치챌 수 있다.
