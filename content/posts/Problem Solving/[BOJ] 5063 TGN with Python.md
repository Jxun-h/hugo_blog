---
author: ["Jxun-h"]
title: "[BOJ] 5063 TGN with Python"
date: "2026-12-15 20:43:25+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/5063" target="_blank">BOJ 5063 TGN</a>

<br>

### 💡 조건

1.  광고하지 않을 때의 수익 **r**, 광고했을 때의 수익 **e**, 광고 비용 **c**가 주어진다.

2.  광고하는 편이 이득이면 `advertise`, 손해면 `do not advertise`,
    같으면 `does not matter` 를 출력한다.

3.  **수학 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
3
0 100 70
100 130 30
-100 -70 40
```

#### 실행결과 1

```py
advertise
does not matter
do not advertise
```

<br>

### ⌨️ 문제 풀이

1.  광고했을 때의 실제 이익은 **e - c** 다. 비용을 빼야 한다.

2.  이 값을 r과 비교하면 세 경우로 갈린다.

    ```py
    if (e - c) > r:
        print('advertise')
    elif (e - c) < r:
        print('do not advertise')
    else:
        print('does not matter')
    ```

3.  비용을 빼지 않고 e와 r만 비교하면 틀린다. 문제의 핵심이 그 부분이다.

4.  출력 문장은 소문자와 공백까지 그대로 맞춰야 한다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n = int(stdin.readline().rstrip())

for step in range(n):
    r, e, c = map(int, stdin.readline().rstrip().split())

    if (e - c) > r:
        print('advertise')

    elif (e - c) < r:
        print('do not advertise')

    else:
        print('does not matter')
```

<br>

### 💾 느낀점

식은 뺄셈 하나지만, 광고 비용을 어디에 넣느냐가 답을 가르는 문제였다.
세 갈래 출력이라 경계(같을 때)를 따로 챙기는 것도 잊지 말아야 했다.
