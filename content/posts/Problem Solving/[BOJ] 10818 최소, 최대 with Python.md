---
author: ["Jxun-h"]
title: "[BOJ] 10818 최소, 최대 with Python"
date: "2026-12-09 11:12:15+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/10818" target="_blank">BOJ 10818 최소, 최대</a>

<br>

### 💡 조건

1.  N개의 정수가 주어진다.

2.  **최솟값과 최댓값**을 공백으로 구분해 출력한다.

3.  1 ≤ N ≤ 1,000,000 이고 정수는 -1,000,000 이상 1,000,000 이하다.

4.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
5
20 10 35 30 7
```

#### 실행결과 1

```py
7 35
```

<br>

### ⌨️ 문제 풀이

1.  표준 함수 `min` 과 `max` 를 쓰면 바로 구해진다.

    ```py
    print(min(a), max(a))
    ```

2.  N이 100만까지라 **입력을 받는 쪽이 더 중요하다.**
    `input()` 대신 `stdin.readline()` 을 쓴다.

3.  정수가 한 줄에 공백으로 모여 있으므로 `split()` 과 `map` 으로 한 번에 바꾼다.

4.  첫 줄의 N은 쓰지 않지만 읽어서 버린다.

5.  두 번 훑는 것이 아깝다면 한 번의 반복으로 둘 다 구할 수도 있지만,
    `min` 과 `max` 는 내부에서 빠르게 돌아 체감 차이가 없다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

int(stdin.readline())
a = list(map(int, stdin.readline().split()))
print(min(a), max(a))
```

<br>

### 💾 느낀점

입력이 100만 개인 문제라 계산보다 **입력 방법**이 통과 여부를 가른다.
표준 함수를 믿고 쓰되, 입력은 직접 챙겨야 한다는 기준이 생긴 문제였다.
