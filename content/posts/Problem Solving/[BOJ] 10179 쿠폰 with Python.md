---
author: ["Jxun-h"]
title: "[BOJ] 10179 쿠폰 with Python"
date: "2026-12-09 10:58:10+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/10179" target="_blank">BOJ 10179 쿠폰</a>

<br>

### 💡 조건

1.  어떤 물건이든 **20% 할인**해 주는 쿠폰이 있다.

2.  원래 가격이 소수점 둘째 자리까지 주어지면 **할인된 가격**을 출력한다.

3.  달러 단위로 출력하고, 나누어떨어지지 않으면 **셋째 자리에서 반올림**해 둘째 자리까지 쓴다.

4.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
3
100.00
59.99
20.00
```

#### 실행결과 1

```py
$80.00
$47.99
$16.00
```

<br>

### ⌨️ 문제 풀이

1.  가격에 소수점이 있으므로 `float` 로 받는다.

2.  20% 할인이므로 원래 가격의 0.2를 빼면 된다.

    ```py
    discount = pay * 0.2
    ```

3.  출력은 `$` 기호를 앞에 붙이고 소수점 둘째 자리까지 맞춘다.
    서식 문자열에 `$` 를 그대로 적어 두면 된다.

    ```py
    print('$%.2f' % round((pay - discount), 2))
    ```

4.  `%.2f` 가 이미 둘째 자리에서 맞춰 주지만, `round` 를 한 번 더 걸어 두었다.

5.  테스트 케이스 수만큼 반복하며 한 줄씩 처리한다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n = int(stdin.readline().rstrip())

for x in range(n):
    pay = float(stdin.readline().rstrip())

    discount = pay * 0.2

    print('$%.2f' % round((pay - discount), 2))
```

<br>

### 💾 느낀점

계산은 곱셈 한 번이지만, 출력 형식에 달러 기호와 자릿수가 함께 걸려 있어 서식 문자열을 쓰게 됐다.
금액을 다룰 때 자릿수를 어디서 맞출지 정해 두는 편이 깔끔하다는 생각이 들었다.
