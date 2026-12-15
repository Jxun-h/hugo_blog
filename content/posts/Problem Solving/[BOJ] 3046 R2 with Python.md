---
author: ["Jxun-h"]
title: "[BOJ] 3046 R2 with Python"
date: "2026-12-15 18:12:15+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "사칙연산", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/3046" target="_blank">BOJ 3046 R2</a>

<br>

### 💡 조건

1.  두 수 R1, R2의 평균 S는 (R1+R2)/2 다.

2.  **R1과 S가 주어질 때 R2** 를 출력한다.

3.  두 수는 -1,000 이상 1,000 이하다.

4.  **구현, 사칙연산 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
11 15
```

#### 실행결과 1

```py
19
```

#### 예제 2

```py
4 3
```

#### 실행결과 2

```py
2
```

<br>

### ⌨️ 문제 풀이

1.  평균의 식을 R2에 대해 풀면 된다.
    `(R1 + R2) / 2 = S` 이므로 `R2 = 2S - R1` 이다.

    ```py
    print((int(s) * 2) - int(r1))
    ```

2.  입력이 한 줄에 두 개라 나눠 받은 뒤 정수로 바꿨다.

3.  S가 정수로 주어지므로 결과도 정수가 된다. 나눗셈을 쓸 일이 없다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

r1, s = stdin.readline().rstrip().split()

print((int(s) * 2) - int(r1))
```

<br>

### 💾 느낀점

식을 옮기는 것이 전부인 문제지만, 평균을 거꾸로 푸는 연습으로는 적당했다.
나눗셈 없이 곱셈과 뺄셈만 남겨 두면 실수 오차를 걱정할 필요도 없다.
