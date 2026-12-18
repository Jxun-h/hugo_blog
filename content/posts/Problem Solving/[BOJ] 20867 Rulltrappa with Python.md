---
author: ["Jxun-h"]
title: "[BOJ] 20867 Rulltrappa with Python"
date: "2026-12-18 09:50:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "사칙연산", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/20867" target="_blank">BOJ 20867 Rulltrappa</a>

<br>

### 💡 조건

1.  에스컬레이터 길이 **M**과 서서 가는 속도 **S**, 걸어가는 속도 **G**가 주어진다.

2.  왼쪽(걷는 줄)은 초당 **A명**이 진입하고 **L명**이 대기 중이며, 오른쪽(서는 줄)은 초당 **B명**이 진입하고 **R명**이 대기 중이다.

3.  걸어가는 쪽이 더 빠르면 `friskus`, 서서 가는 쪽이 더 빠르면 `latmask` 를 출력한다.

4.  **수학, 사칙연산 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
50 1 2
1 1
0 0
```

#### 실행결과 1

```py
friskus
```

#### 예제 2

```py
50 1 1
1 0.5
7 3
```

#### 실행결과 2

```py
latmask
```

#### 예제 3

```py
100 2 4
0.5 0.3
52 24
```

#### 실행결과 3

```py
friskus
```

<br>

### ⌨️ 문제 풀이

1.  `m, s, g`, `a, b`, `l, r` 를 실수로 입력받는다.

2.  각 줄에서 걸리는 시간은 **줄 서서 기다리는 시간 + 에스컬레이터를 타고 올라가는 시간**이다.  
    왼쪽 줄(`fri`)은 `(1 / a) * l + m / g`, 오른쪽 줄(`lat`)은 `(1 / b) * r + m / s` 로 구한다.

    ```py
    fri = (1 / a) * l + m / g
    lat = (1 / b) * r + m / s
    ```

3.  두 시간을 비교해 `fri < lat` 이면 `friskus`, 아니면 `latmask` 를 출력한다.

4.  두 선택지의 시간 차가 최소 1초 이상임이 보장되어 있어 동률 처리는 따로 필요 없다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

m, s, g = map(float, stdin.readline().split())
a, b = map(float, stdin.readline().split())
l, r = map(float, stdin.readline().split())

fri = (1 / a) * l + m / g
lat = (1 / b) * r + m / s
print("friskus" if fri < lat else "latmask")
```

<br>

### 💾 느낀점

스웨덴어 지문이라 변수마다 어떤 줄에 해당하는지 대응시키는 데 시간이 조금 걸렸다.
대기 시간과 이동 시간을 더하는 식만 세우고 나면 비교 한 줄로 깔끔하게 끝나는 문제였다.
