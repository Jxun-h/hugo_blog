---
author: ["Jxun-h"]
title: "[BOJ] 2985 세 수 with Python"
date: "2026-12-15 18:05:25+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "브루트포스", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/2985" target="_blank">BOJ 2985 세 수</a>

<br>

### 💡 조건

1.  세 자연수가 주어진다. 원래는 **등호 하나와 사칙연산 기호 하나**로 이어진 등식이었다.

2.  숫자의 **순서를 유지**한 채 원래 등식을 복원해 출력한다.

3.  정답이 여러 개면 아무거나 하나만 출력하면 된다. 항상 정답이 존재한다.

4.  수는 100 이하의 자연수다.

5.  **구현, 브루트포스 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
5 3 8
```

#### 실행결과 1

```py
5+3=8
```

#### 예제 2

```py
5 15 3
```

#### 실행결과 2

```py
5=15/3
```

<br>

### ⌨️ 문제 풀이

1.  등호가 들어갈 자리는 **두 군데**(앞쪽·뒤쪽)이고 연산 기호는 **네 가지**다.
    경우가 여덟 가지뿐이라 전부 확인하면 된다.

2.  연산 기호를 바꿔 가며 문자열로 식을 만들고 `eval` 로 계산해 비교했다.

    ```py
    if eval(a + step + b) == int(c):
        print('{}{}{}={}'.format(a, step, b, c))
    ```

3.  앞 두 수를 계산한 값이 세 번째 수와 같으면 `a?b=c` 형태이고,
    뒤 두 수를 계산한 값이 첫 번째 수와 같으면 `a=b?c` 형태다.

4.  나눗셈은 결과가 실수가 되지만, 파이썬은 `5 == 5.0` 을 참으로 보기 때문에 비교가 그대로 된다.

5.  첫 번째 형태를 찾으면 바로 멈추고, 두 번째 형태는 찾는 대로 출력한다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

arr = ['+', '-', '*', '/']
a, b, c = map(str, stdin.readline().rstrip().split())

for step in arr:
    if eval(a + step + b) == int(c):
        print('{}{}{}={}'.format(a, step, b, c))
        break

    elif int(a) == eval(b + step + c):
        print('{}={}{}{}'.format(a, b, step, c))
```

<br>

### 💾 느낀점

경우의 수가 적을 때 문자열로 식을 만들어 `eval` 로 계산하는 방법은 코드가 짧아 편하다.
다만 식을 직접 계산하는 것보다 의도가 덜 드러나서, 설명을 적어 두지 않으면 나중에 읽기 어려울 것 같다.
