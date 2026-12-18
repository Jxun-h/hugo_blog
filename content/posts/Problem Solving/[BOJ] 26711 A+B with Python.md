---
author: ["Jxun-h"]
title: "[BOJ] 26711 A+B with Python"
date: "2026-12-18 11:10:25+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "임의 정밀도 / 큰 수 연산", "사칙연산", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/26711" target="_blank">BOJ 26711 A+B</a>

<br>

### 💡 조건

1.  최대 **5,000자리**의 양의 정수 **a**와 **b**가 두 줄에 걸쳐 주어진다.

2.  두 수의 합 **a + b**를 출력한다.

3.  **임의 정밀도 / 큰 수 연산, 사칙연산 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
1997
25
```

#### 실행결과 1

```py
2022
```

<br>

### ⌨️ 문제 풀이

1.  파이썬의 `int` 는 임의 정밀도를 지원하므로 최대 5,000자리 정수라도 별도 문자열 덧셈 없이 바로 더할 수 있다.

2.  두 줄을 각각 `int` 로 읽어 합을 출력한다.

    ```py
    a=int(input())
    print(a + int(input()))
    ```

<br>

### 🖥 소스 코드

```py
a=int(input())
print(a + int(input()))
```

<br>

### 💾 느낀점

폴란드어 지문이지만 5,000자리 큰 수의 A+B 문제임을 바로 알 수 있었다.
파이썬 기본 정수형 덕분에 두 줄로 간단히 해결했다.
