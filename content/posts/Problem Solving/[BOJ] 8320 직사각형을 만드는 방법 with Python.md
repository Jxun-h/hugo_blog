---
author: ["Jxun-h"]
title: "[BOJ] 8320 직사각형을 만드는 방법 with Python"
date: "2026-12-15 18:46:25+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "수학", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/8320" target="_blank">BOJ 8320 직사각형을 만드는 방법</a>

<br>

### 💡 조건

1.  한 변이 1인 정사각형 **n개 이하**로 만들 수 있는 직사각형의 개수를 센다.

2.  이동하거나 회전해서 같아지는 직사각형은 **같은 것**으로 본다.

3.  직사각형은 정사각형으로 빈틈없이 채워져야 한다.

4.  n은 1 이상 10,000 이하다.

5.  **구현, 수학 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
6
```

#### 실행결과 1

```py
8
```

<br>

### ⌨️ 문제 풀이

1.  넓이가 k인 직사각형은 **k의 약수 쌍 (a, b)** 하나당 하나씩 만들어진다.
    회전해서 같아지는 것을 하나로 보므로 `a ≤ b` 인 쌍만 센다.

2.  그래서 넓이 k인 직사각형의 개수는 **약수의 개수를 2로 나눠 올림한 값**이다.
    k가 제곱수면 약수 개수가 홀수라 정사각형 하나가 짝 없이 남는다.

    ```py
    if tmp % 2 != 0:
        tmp += 1
    ```

3.  넓이를 1부터 n까지 돌며 그 값을 모두 더하면 답이다.

4.  약수는 1부터 k까지 나눠 보며 셌다. n이 10,000이라 이 방식으로도 통과한다.

5.  약수를 제곱근까지만 확인하면 같은 결과를 훨씬 적은 횟수로 셀 수 있다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n = int(stdin.readline().rstrip())

result = 0
for step in range(1, n+1):
    tmp = 0
    for x in range(1, step + 1):
        if step % x == 0:
            tmp += 1

    if tmp % 2 != 0:
        tmp += 1

    if tmp // 2 <= 1:
        result += 1
    else:
        result += (tmp // 2)

print(result)
```

<br>

### 💾 느낀점

직사각형을 세는 문제가 약수 쌍을 세는 문제로 바뀌는 지점이 이 문제의 핵심이었다.
제곱수에서 약수 개수가 홀수가 된다는 점만 챙기면 나머지는 더하기였다.
