---
author: ["Jxun-h"]
title: "[BOJ] 10757 큰 수 A+B with Python"
date: "2026-12-09 11:07:05+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "수학", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/10757" target="_blank">BOJ 10757 큰 수 A+B</a>

<br>

### 💡 조건

1.  두 정수 A와 B를 입력받아 **A+B** 를 출력한다.

2.  A와 B는 0보다 크고 **10의 10000제곱보다 작다.**

3.  **구현, 수학 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
9223372036854775807 9223372036854775808
```

#### 실행결과 1

```py
18446744073709551615
```

<br>

### ⌨️ 문제 풀이

1.  수가 1만 자리까지 올 수 있어서, 보통의 언어라면 **큰 수 덧셈을 직접 구현**해야 한다.

2.  하지만 파이썬 정수는 **자릿수 제한이 없다.**
    메모리가 허락하는 한 얼마든지 커지므로 그냥 더하면 된다.

3.  그래서 A+B 문제와 코드가 똑같다.

    ```py
    print(sum(list(map(int, stdin.readline().rstrip().split()))))
    ```

4.  입력을 공백으로 나눠 정수로 바꾸고 `sum` 에 넘겼다.

5.  자릿수가 커도 `int()` 가 그대로 받아 주고, 출력도 잘려 나가지 않는다.

<br>

### 🖥 소스 코드

```py
from sys import stdin
print(sum(list(map(int, stdin.readline().rstrip().split()))))
```

<br>

### 💾 느낀점

다른 언어였다면 자리별로 더하고 받아올림을 처리해야 하는 문제인데, 파이썬에서는 기본 A+B와 구분되지 않았다.
언어가 가진 성질이 문제의 난이도를 통째로 바꿔 놓는 예라고 생각했다.
