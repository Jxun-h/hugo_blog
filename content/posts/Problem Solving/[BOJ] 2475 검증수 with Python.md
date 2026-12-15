---
author: ["Jxun-h"]
title: "[BOJ] 2475 검증수 with Python"
date: "2026-12-15 17:45:05+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "사칙연산", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/2475" target="_blank">BOJ 2475 검증수</a>

<br>

### 💡 조건

1.  고유번호의 처음 5자리 숫자가 주어진다.

2.  **각 숫자를 제곱한 수의 합을 10으로 나눈 나머지**가 검증수다.

3.  그 검증수를 출력한다.

4.  **구현, 사칙연산 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
0 4 2 5 6
```

#### 실행결과 1

```py
1
```

<br>

### ⌨️ 문제 풀이

1.  숫자가 정확히 5개이므로 **다섯 변수로 한 번에 받아** 썼다.

    ```py
    a,b,c,d,e = map(int,sys.stdin.readline().split())
    ```

2.  각각 제곱해서 더하고 10으로 나눈 나머지를 그대로 출력한다.

    ```py
    print((a ** 2 + b ** 2 + c ** 2 + d ** 2 + e ** 2) % 10)
    ```

3.  입력 개수가 고정이라 반복문을 쓰지 않아도 된다.
    개수가 달라질 수 있는 문제였다면 리스트로 받아 `sum` 을 썼을 것이다.

4.  제곱의 합이 커 봐야 405라 자료형 걱정도 없다.

<br>

### 🖥 소스 코드

```py
import sys

a,b,c,d,e = map(int,sys.stdin.readline().split())
print((a ** 2 + b ** 2 + c ** 2 + d ** 2 + e ** 2) % 10)
```

<br>

### 💾 느낀점

문제 설명은 검증수라는 말로 포장돼 있지만 결국 제곱의 합을 10으로 나눈 나머지다.
입력 개수가 고정이면 변수로 풀어 받는 쪽이 식이 더 읽기 쉽다는 걸 느꼈다.
