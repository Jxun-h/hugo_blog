---
author: ["Jxun-h"]
title: "[BOJ] 2338 긴자리 계산 with Python"
date: "2026-12-15 20:15:35+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/2338" target="_blank">BOJ 2338 긴자리 계산</a>

<br>

### 💡 조건

1.  두 수 A, B를 입력받아 **A+B, A-B, A×B**를 차례로 출력한다.

2.  각 수는 **1,000자리**를 넘지 않고 **음수도** 주어진다.

3.  답이 0인 경우를 빼고는 0으로 시작하면 안 된다.

4.  **수학 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
1
-1
```

#### 실행결과 1

```py
0
2
-1
```

<br>

### ⌨️ 문제 풀이

1.  파이썬은 정수 자릿수 제한이 없어 **그대로 계산하면** 된다.

    ```py
    print(a + b)
    print(a - b)
    print(a * b)
    ```

2.  음수도 그대로 처리되고, 앞에 0이 붙는 일도 없다.
    `int` 로 바꾸는 순간 불필요한 0이 사라지기 때문이다.

3.  다른 언어라면 **큰 수의 덧셈·뺄셈·곱셈을 모두 직접 구현**해야 한다.
    특히 부호가 다른 뺄셈과 자리올림 처리가 손이 많이 간다.

4.  0을 출력할 때 `-0` 이 나오지 않도록 하는 처리도 직접 구현할 때만 필요하다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

ipt = stdin.readline

a = int(ipt().rstrip())
b = int(ipt().rstrip())

print(a + b)
print(a - b)
print(a * b)
```

<br>

### 💾 느낀점

큰 수 연산 세 가지를 한꺼번에 묻는 문제인데 파이썬에서는 세 줄이다.
직접 구현한다면 어떤 부분이 까다로운지 떠올려 보는 것으로 공부를 대신했다.
