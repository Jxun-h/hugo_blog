---
author: ["Jxun-h"]
title: "[BOJ] 16430 제리와 톰 with Python"
date: "2026-12-15 19:53:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "사칙연산", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/16430" target="_blank">BOJ 16430 제리와 톰</a>

<br>

### 💡 조건

1.  치즈 **1kg** 에서 **A/B kg** 을 빼앗겼다.

2.  남은 치즈의 무게를 **분수 꼴**로 출력한다. (분자와 분모를 공백으로 구분)

3.  A와 B는 서로소이고 1 ≤ A < B ≤ 9 다.

4.  **수학, 사칙연산 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
2 7
```

#### 실행결과 1

```py
5 7
```

#### 예제 2

```py
5 8
```

#### 실행결과 2

```py
3 8
```

<br>

### ⌨️ 문제 풀이

1.  `1 - A/B` 를 분수로 쓰면 **(B - A) / B** 다.

    ```py
    print(b-a, b)
    ```

2.  A와 B가 서로소이면 **B - A와 B도 서로소**이므로 약분할 필요가 없다.
    B와 A의 공약수가 없으면 B와 B-A의 공약수도 없기 때문이다.

3.  그래서 분자와 분모를 그대로 출력하면 된다.

4.  실수로 바꿔 계산하면 오차가 생기므로 분수 그대로 다루는 것이 맞다.

<br>

### 🖥 소스 코드

```py
from sys import stdin
a, b = map(int, stdin.readline().split())
print(b-a, b)
```

<br>

### 💾 느낀점

서로소 조건이 곧 "약분하지 않아도 된다"는 뜻이라는 점을 확인하고 나니 뺄셈 하나로 끝났다.
분수 문제는 실수로 바꾸지 않고 분자와 분모를 따로 다루는 편이 거의 항상 안전하다.
