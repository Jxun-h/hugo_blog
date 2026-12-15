---
author: ["Jxun-h"]
title: "[BOJ] 4562 No Brainer with Python"
date: "2026-12-15 18:18:35+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/4562" target="_blank">BOJ 4562 No Brainer</a>

<br>

### 💡 조건

1.  좀비가 먹은 뇌의 수 **X** 와 살아남는 데 필요한 뇌의 수 **Y** 가 주어진다.

2.  **X가 Y 이상이면 `MMM BRAINS`**, 아니면 `NO BRAINS` 를 출력한다.

3.  첫 줄에 테스트 케이스의 수가 주어진다.

4.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
3
4 5
3 3
4 3
```

#### 실행결과 1

```py
NO BRAINS
MMM BRAINS
MMM BRAINS
```

<br>

### ⌨️ 문제 풀이

1.  비교 한 번이면 끝난다. 조건이 **"이상"** 이므로 같을 때도 `MMM BRAINS` 다.

    ```py
    if a >= b:
        print("MMM BRAINS")
    ```

2.  테스트 케이스 수만큼 반복하며 줄마다 출력한다.

3.  출력 문장은 대문자와 공백까지 그대로 맞춰야 한다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

for _ in range(int(stdin.readline())):
    a, b = map(int, stdin.readline().split())
    if a >= b:
        print("MMM BRAINS")
    else:
        print("NO BRAINS")
```

<br>

### 💾 느낀점

문제는 짧지만 "이상"과 "초과"를 구분하는 자리가 있어 문장을 한 번 더 읽게 된다.
영어 문제는 조건이 부등호로 적혀 있지 않은 경우가 많아 해석이 곧 풀이가 된다.
