---
author: ["Jxun-h"]
title: "[BOJ] 27294 몇개고？ with Python"
date: "2026-12-18 11:10:35+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/27294" target="_blank">BOJ 27294 몇개고?</a>

<br>

### 💡 조건

1.  시각 **T** (0 ≤ T ≤ 23)와 술 동반 여부 **S** (0 또는 1)가 주어진다.

2.  `12 ≤ T ≤ 16` 이 점심 시간이며, **점심 식사이면서 술과 같이 먹지 않을 때(`S = 0`)는 `320`**, 그 외에는 `280` 을 출력한다.

3.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
16 0
```

#### 실행결과 1

```py
320
```

#### 예제 2

```py
14 1
```

#### 실행결과 2

```py
280
```

#### 예제 3

```py
17 0
```

#### 실행결과 3

```py
280
```

#### 예제 4

```py
10 1
```

#### 실행결과 4

```py
280
```

<br>

### ⌨️ 문제 풀이

1.  시각 `t` 와 술 여부 `s` 를 입력받고, `t` 의 구간에 따라 시간대 `spe` 를 `'m'`(아침), `'l'`(점심, `12 ≤ t ≤ 16`), `'d'`(저녁)로 분류한다.

    ```py
    if t < 12:
        spe = 'm'
    elif 11 < t < 17:
        spe = 'l'
    else:
        spe = 'd'
    ```

2.  술을 마시거나(`s`) 점심이 아니면(`not spe == 'l'`) `ans = 280`, 점심이면서 술을 마시지 않으면(`spe == 'l' and not s`) `ans = 320` 으로 정해 출력한다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

t, s = map(int, stdin.readline().split())
spe, ans = '', 0
if t < 12:
    spe = 'm'
elif 11 < t < 17:
    spe = 'l'
else:
    spe = 'd'

if s or not spe == 'l':
    ans = 280
elif spe == 'l' and not s:
    ans = 320

print(ans)
```

<br>

### 💾 느낀점

시간대 분류와 술 여부 조건을 지문 문장 그대로 옮겨 구현한 문제였다.
점심 구간인 `12 <= t <= 16` 의 경계값만 `11 < t < 17` 로 정확히 맞춰 주었다.
