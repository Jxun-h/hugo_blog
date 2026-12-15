---
author: ["Jxun-h"]
title: "[BOJ] 8710 Koszykarz with Python"
date: "2026-12-15 21:00:20+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/8710" target="_blank">BOJ 8710 Koszykarz</a>

<br>

### 💡 조건

1.  현재 키 **k**에서 목표 키 **w**까지, 한 번 때릴 때마다 **m cm**씩 커진다.

2.  목표에 닿기 위한 **최소 횟수**를 출력한다.

3.  **수학 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
180 202 10
```

#### 실행결과 1

```py
3
```

<br>

### ⌨️ 문제 풀이

1.  필요한 높이는 `w - k` 이고, 한 번에 m씩 커지므로 **올림 나눗셈**이다.

    ```py
    if (y - x) % n != 0:
        cnt = 1
    else:
        cnt = 0
    print((y - x) // n + cnt)
    ```

2.  나머지가 있으면 한 번 더 때려야 하므로 1을 더한다.

3.  `-(-(w-k) // m)` 이나 `(w - k + m - 1) // m` 으로 한 줄에 쓸 수도 있다.

4.  이미 목표보다 크면 차이가 음수가 되는데, 입력이 그런 경우를 주지 않는다.

<br>

### 🖥 소스 코드

```py
from sys import stdin
x, y, n = map(int, stdin.readline().rstrip().split())

if (y - x) % n != 0:
    cnt = 1
else:
    cnt = 0

print((y - x) // n + cnt)
```

<br>

### 💾 느낀점

올림 나눗셈을 조건문으로 적은 전형적인 코드인데, 식 하나로 줄일 수 있는 자리다.
같은 계산이 여러 문제에서 반복해서 나오니 한 가지 형태로 외워 두는 편이 낫겠다.
