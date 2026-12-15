---
author: ["Jxun-h"]
title: "[BOJ] 9498 시험 성적 with Python"
date: "2026-12-15 18:50:30+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/9498" target="_blank">BOJ 9498 시험 성적</a>

<br>

### 💡 조건

1.  시험 점수가 주어진다.

2.  **90~100은 A, 80~89는 B, 70~79는 C, 60~69는 D**, 나머지는 **F** 를 출력한다.

3.  점수는 0 이상 100 이하의 정수다.

4.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
100
```

#### 실행결과 1

```py
A
```

<br>

### ⌨️ 문제 풀이

1.  구간을 그대로 조건문으로 옮기면 된다.

    ```py
    if 90 <= g <= 100:
        print('A')
    elif 80 <= g <= 89:
        print('B')
    ```

2.  파이썬은 **범위를 이어서** 쓸 수 있어 표와 모양이 비슷해진다.

3.  `elif` 로 이어 쓰면 위 조건이 걸러진 상태이므로 아래쪽 경계만 봐도 된다.
    위아래를 모두 적은 것은 표를 그대로 옮긴 것이다.

4.  60 미만은 모두 F이므로 `else` 로 받았다.

<br>

### 🖥 소스 코드

```py
from sys import stdin
g = int(stdin.readline())
if 90 <= g <= 100:
    print('A')
elif 80 <= g <= 89:
    print('B')
elif 70 <= g <= 79:
    print('C')
elif 60 <= g <= 69:
    print('D')
else:
    print('F')
```

<br>

### 💾 느낀점

조건을 표 그대로 옮기면 읽기는 쉬운데 조건이 중복된다는 점이 눈에 띈다.
`elif` 가 앞 조건을 이미 걸러 준다는 걸 믿으면 한쪽 경계만 적어도 된다.
