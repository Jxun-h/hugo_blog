---
author: ["Jxun-h"]
title: "[BOJ] 25311 UCPC에서 가장 쉬운 문제 번호는？ with Python"
date: "2026-12-18 10:57:15+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/25311" target="_blank">BOJ 25311 UCPC에서 가장 쉬운 문제 번호는?</a>

<br>

### 💡 조건

1.  UCPC 개최 연도 **y** (2018 ≤ y ≤ 2022)가 주어진다.

2.  해당 연도 UCPC 예선에서 출제진이 의도한 **가장 쉬운 문제의 번호**를 영어 대문자 한 글자로 출력한다.

3.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
2018
```

#### 실행결과 1

```py
A
```

<br>

### ⌨️ 문제 풀이

1.  2018년부터 2022년까지 UCPC 예선에서 가장 쉬운 문제의 번호는 매번 **A번**이었다.

2.  연도 입력을 한 줄 읽은 뒤 그대로 `"A"` 를 출력한다.

    ```py
    input()
    print("A")
    ```

<br>

### 🖥 소스 코드

```py
input()
print("A")
```

<br>

### 💾 느낀점

2018~2021년 예시와 2022년 본 문제 자체가 모두 A번이라는 사실만 확인하면 두 줄로 끝나는 문제였다.
지문은 길지만 핵심 조건이 한 문장으로 요약되는 대회 첫 문제 특유의 구성이다.
