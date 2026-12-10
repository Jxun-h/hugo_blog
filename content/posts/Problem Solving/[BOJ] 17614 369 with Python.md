---
author: ["Jxun-h"]
title: "[BOJ] 17614 369 with Python"
date: "2026-12-10 09:55:35+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/17614" target="_blank">BOJ 17614 369</a>

<br>

### 💡 조건

1.  369게임을 1부터 N까지 진행한다. (1 ≤ N ≤ 10<sup>6</sup>)

2.  수에 **3, 6, 9가 포함되면 그 개수만큼 박수**를 친다.

3.  N까지 진행했을 때 듣게 되는 **박수의 총 횟수**를 출력한다.

4.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
14
```

#### 실행결과 1

```py
4
```

#### 예제 2

```py
36
```

#### 실행결과 2

```py
18
```

<br>

### ⌨️ 문제 풀이

1.  N이 100만까지라 **1부터 N까지 모두 확인해도** 충분하다.

2.  수마다 자리를 하나씩 떼어 보며 3, 6, 9인지 센다.

    ```py
    if chk % 10 == 3 or chk % 10 == 6 or chk % 10 == 9:
        result += 1
    chk //= 10
    ```

3.  10으로 나눈 나머지가 일의 자리이고, 10으로 나누면 다음 자리로 넘어간다.

4.  남은 값이 3보다 작아지면 더 볼 자리가 없으므로 멈춘다.

5.  3보다 작은 수는 애초에 박수가 없으므로 반복을 3부터 시작했다.

6.  문자열로 바꿔 `count` 를 세 번 부르는 방법도 있지만, 나눗셈 쪽이 조금 더 빠르다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n = int(stdin.readline().rstrip())
result = 0

for num in range(3, n+1):
    chk = num
    while 1:
        if chk < 3:
            break
        if chk % 10 == 3 or chk % 10 == 6 or chk % 10 == 9:
            result += 1
        chk //= 10

print(result)
```

<br>

### 💾 느낀점

자릿수를 하나씩 떼어 보는 전형적인 형태인데, 개수만큼 박수를 친다는 점 때문에 찾으면 멈추지 않고 끝까지 세야 했다.
범위를 먼저 확인하고 전부 돌아도 되는지 판단하는 습관이 여기서도 그대로 쓰였다.
