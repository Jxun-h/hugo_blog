---
author: ["Jxun-h"]
title: "[BOJ] 25304 영수증 with Python"
date: "2026-12-18 10:57:10+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/25304" target="_blank">BOJ 25304 영수증</a>

<br>

### 💡 조건

1.  영수증에 적힌 총 금액 **X**와 구매한 물건 종류 수 **N**이 주어진다.

2.  이어서 N줄에 걸쳐 각 물건의 가격 **a**와 개수 **b**가 주어진다.

3.  계산한 총 금액이 **X**와 일치하면 `Yes`, 다르면 `No` 를 출력한다.

4.  **수학, 구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
260000
4
20000 5
30000 2
10000 6
5000 8
```

#### 실행결과 1

```py
Yes
```

#### 예제 2

```py
250000
4
20000 5
30000 2
10000 6
5000 8
```

#### 실행결과 2

```py
No
```

<br>

### ⌨️ 문제 풀이

1.  영수증 총 금액 `n` 을 입력받고, 합산 변수 `res = 0` 을 초기화한다.

2.  물건 종류 수만큼 반복하며 가격 `a` 와 개수 `b` 를 읽어 `res += a * b` 로 누적한다.

    ```py
    for _ in range(int(stdin.readline())):
        a, b = map(int, stdin.readline().split())
        res += a * b
    ```

3.  반복이 끝나면 `res == n` 여부에 따라 `'Yes'` 또는 `'No'` 를 출력한다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n = int(stdin.readline())
res = 0

for _ in range(int(stdin.readline())):
    a, b = map(int, stdin.readline().split())
    res += a * b

print('Yes' if res == n else 'No')
```

<br>

### 💾 느낀점

각 항목의 `가격 × 개수` 를 모두 더해 영수증 총액과 비교하는 기본 반복문 문제였다.
출력 문자열이 `YES/NO` 가 아니라 `Yes/No` 대소문자 형태인 점만 맞춰 주었다.
