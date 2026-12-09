---
author: ["Jxun-h"]
title: "[BOJ] 8545 Zadanie próbne with Python"
date: "2026-12-09 10:21:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "문자열", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/8545" target="_blank">BOJ 8545 Zadanie próbne</a>

<br>

### 💡 조건

1.  세 글자로 이루어진 단어가 한 줄 주어진다.

2.  그 단어를 **뒤집어** 출력한다.

3.  입력도 출력도 한 줄뿐이다.

4.  **문자열 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
abc
```

#### 실행결과 1

```py
cba
```

<br>

### ⌨️ 문제 풀이

1.  뒤집기는 슬라이싱의 **걸음 값을 -1** 로 주면 끝난다.

    ```py
    print(input().rstrip()[::-1])
    ```

2.  `[::-1]` 은 처음부터 끝까지를 한 칸씩 거꾸로 가져오라는 뜻이다.
    `reversed` 로 돌린 뒤 다시 이어 붙일 필요가 없다.

3.  `input()` 은 개행을 떼어 주지만, 줄 끝에 공백이 섞여 들어오는 경우를 막으려고 `rstrip()` 을 한 번 더 걸었다.

4.  세 글자라는 조건이 있지만 길이에 상관없이 같은 코드가 동작한다.

<br>

### 🖥 소스 코드

```py
print(input().rstrip()[::-1])
```

<br>

### 💾 느낀점

문제 설명이 폴란드어로 되어 있어서 예제를 먼저 보고 뜻을 짐작했다.
할 일 자체는 뒤집기 하나라 슬라이싱 한 줄로 끝났다.
