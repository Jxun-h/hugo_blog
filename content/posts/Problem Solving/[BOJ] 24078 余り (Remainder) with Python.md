---
author: ["Jxun-h"]
title: "[BOJ] 24078 余り (Remainder) with Python"
date: "2026-12-18 10:28:15+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "사칙연산", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/24078" target="_blank">BOJ 24078 余り (Remainder)</a>

<br>

### 💡 조건

1.  양의 정수 **X** (1 ≤ X ≤ 100)가 주어진다.

2.  **X를 21로 나눈 나머지**를 출력한다.

3.  **수학, 사칙연산 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
50
```

#### 실행결과 1

```py
8
```

#### 예제 2

```py
42
```

#### 실행결과 2

```py
0
```

#### 예제 3

```py
5
```

#### 실행결과 3

```py
5
```

<br>

### ⌨️ 문제 풀이

1.  정수 입력을 받아 나머지 연산자 `% 21` 결과를 그대로 출력한다.

    ```py
    print(int(input()) % 21)
    ```

<br>

### 🖥 소스 코드

```py
print(int(input()) % 21)
```

<br>

### 💾 느낀점

입력 정수를 21로 나눈 나머지를 구하는 한 줄짜리 기본 사칙연산 문제였다.
