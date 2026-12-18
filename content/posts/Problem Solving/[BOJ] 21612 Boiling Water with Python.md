---
author: ["Jxun-h"]
title: "[BOJ] 21612 Boiling Water with Python"
date: "2026-12-18 09:50:35+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/21612" target="_blank">BOJ 21612 Boiling Water</a>

<br>

### 💡 조건

1.  물이 끓는 온도 **B** (80 ≤ B ≤ 200)가 주어진다.

2.  대기압은 **P = 5 × B - 400** 으로 계산하며, 첫째 줄에 **P**를 출력한다.

3.  둘째 줄에는 해수면(100 kPa)보다 높으면(`P < 100`) `1`, 같으면 `0`, 낮으면(`P > 100`) `-1` 을 출력한다.

4.  **수학, 구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
99
```

#### 실행결과 1

```py
95
1
```

#### 예제 2

```py
102
```

#### 실행결과 2

```py
110
-1
```

<br>

### ⌨️ 문제 풀이

1.  온도를 `n` 으로 입력받아 `res = 5 * n - 400` 을 계산하고 먼저 출력한다.

2.  해수면 대기압은 100 kPa이고, 고도가 높아질수록 대기압이 낮아지므로 부호 방향에 주의한다.  
    `res < 100` 이면 해수면 위(`1`), `res > 100` 이면 해수면 아래(`-1`), 같으면 해수면(`0`)을 출력한다.

    ```py
    if res < 100:
        print(1)
    elif res > 100:
        print(-1)
    else:
        print(0)
    ```

<br>

### 🖥 소스 코드

```py
n = int(input())
res = 5 * n - 400
print(res)
if res < 100:
    print(1)
elif res > 100:
    print(-1)
else:
    print(0)
```

<br>

### 💾 느낀점

대기압이 낮을수록 고도가 높아서 `res < 100` 일 때 `1`, `res > 100` 일 때 `-1` 이라는 부호 방향만 헷갈리지 않으면 되는 문제였다.
공식과 기준값이 지문에 그대로 나와 있어 조건문으로 옮기기 쉬웠다.
