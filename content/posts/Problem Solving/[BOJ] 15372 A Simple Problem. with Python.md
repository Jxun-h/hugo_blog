---
author: ["Jxun-h"]
title: "[BOJ] 15372 A Simple Problem. with Python"
date: "2026-12-15 19:31:30+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/15372" target="_blank">BOJ 15372 A Simple Problem.</a>

<br>

### 💡 조건

1.  양의 정수 N이 주어진다.

2.  **N의 제곱의 배수** 중 가장 작은 양의 정수 K를 출력한다.

3.  테스트 케이스가 최대 200,000개다.

4.  **수학 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
1
1
```

#### 실행결과 1

```py
1
```

<br>

### ⌨️ 문제 풀이

1.  N²의 배수 중 가장 작은 양수는 **N² 자신**이다.

    ```py
    print(int(stdin.readline()) ** 2)
    ```

2.  문제 설명이 길지만 요구하는 것은 제곱 한 번이다.

3.  테스트 케이스가 20만 개라 입력을 `stdin` 으로 읽었다.

4.  출력도 20만 줄이라, 더 빠르게 하려면 결과를 모아 한 번에 출력하는 방법도 있다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

for _ in range(int(stdin.readline())):
    print(int(stdin.readline()) ** 2)
```

<br>

### 💾 느낀점

정의를 그대로 읽으면 답이 N²이라는 것이 바로 나오는데, 설명이 길어 한 번 더 확인하게 됐다.
입출력이 20만 줄이라 계산보다 읽고 쓰는 속도가 더 중요한 문제였다.
