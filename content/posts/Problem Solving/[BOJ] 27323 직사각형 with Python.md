---
author: ["Jxun-h"]
title: "[BOJ] 27323 직사각형 with Python"
date: "2026-12-18 11:27:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "기하학", "사칙연산", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/27323" target="_blank">BOJ 27323 직사각형</a>

<br>

### 💡 조건

1.  직사각형의 세로 길이 **A**와 가로 길이 **B**가 두 줄에 걸쳐 주어진다. (1 ≤ A, B ≤ 100)

2.  직사각형의 넓이(**A × B**)를 단위 없이 출력한다.

3.  **수학, 기하학, 사칙연산 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
2
3
```

#### 실행결과 1

```py
6
```

#### 예제 2

```py
100
1
```

#### 실행결과 2

```py
100
```

#### 예제 3

```py
4
4
```

#### 실행결과 3

```py
16
```

<br>

### ⌨️ 문제 풀이

1.  두 줄로 들어오는 정수를 각각 `int(input())` 으로 읽어 바로 곱해 출력한다.

    ```py
    print(int(input()) * int(input()))
    ```

<br>

### 🖥 소스 코드

```py
print(int(input()) * int(input()))
```

<br>

### 💾 느낀점

세로와 가로 길이를 곱해 넓이를 출력하는 한 줄짜리 기본 사칙연산 문제였다.
