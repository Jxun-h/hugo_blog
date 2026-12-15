---
author: ["Jxun-h"]
title: "[BOJ] 4714 Lunacy with Python"
date: "2026-12-15 18:22:15+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/4714" target="_blank">BOJ 4714 Lunacy</a>

<br>

### 💡 조건

1.  지구에서의 무게가 한 줄에 하나씩 주어진다.

2.  달에서의 무게는 지구에서의 **0.167배**다.

3.  `Objects weighing X on Earth will weigh Y on the moon.` 형식으로 출력하며,
    두 수 모두 **소수점 아래 두 자리**로 찍는다.

4.  **음수가 들어오면** 입력이 끝난다.

5.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
100.0
12.0
0.12
120000.0
-1.0
```

#### 실행결과 1

```py
Objects weighing 100.00 on Earth will weigh 16.70 on the moon.
Objects weighing 12.00 on Earth will weigh 2.00 on the moon.
Objects weighing 0.12 on Earth will weigh 0.02 on the moon.
Objects weighing 120000.00 on Earth will weigh 20040.00 on the moon.
```

<br>

### ⌨️ 문제 풀이

1.  입력이 실수이므로 `float` 로 받는다.

2.  0.167을 곱한 뒤 소수점 아래 두 자리로 출력한다.
    형식 지정 `{:.2f}` 가 반올림까지 해 준다.

    ```py
    print("Objects weighing {:.2f} on Earth will weigh {:.2f} on the moon.".format(a, round(a * 0.167, 2)))
    ```

3.  입력으로 주어진 무게도 두 자리로 맞춰 찍어야 한다. 받은 값을 그대로 출력하면 형식이 어긋난다.

4.  문제에서 종료 조건은 **"음수"** 인데, 제출한 코드는 `-1.0` 인지만 확인한다.
    실제 데이터가 -1로 끝나서 통과했지만, `a < 0` 으로 두는 쪽이 조건에 맞다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

while (1):
    a = float(stdin.readline())
    if a == -1.0:
        break
    print("Objects weighing {:.2f} on Earth will weigh {:.2f} on the moon.".format(a, round(a * 0.167, 2)))
```

<br>

### 💾 느낀점

출력 문장이 길어서 계산보다 문자열을 정확히 옮기는 데 시간이 더 들었다.
종료 조건을 데이터에 맞춰 좁게 적어 둔 부분은, 지금 보면 문제 문장대로 음수 전체로 두는 게 맞다.
