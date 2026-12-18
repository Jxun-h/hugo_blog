---
author: ["Jxun-h"]
title: "[BOJ] 24264 알고리즘 수업 - 알고리즘의 수행 시간 3 with Python"
date: "2026-12-18 10:38:10+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/24264" target="_blank">BOJ 24264 알고리즘 수업 - 알고리즘의 수행 시간 3</a>

<br>

### 💡 조건

1.  `1` 부터 `n` 까지 이중 반복문으로 `A[i] × A[j]` 를 누적하는 `MenOfPassion` 알고리즘과 **n** (1 ≤ n ≤ 500,000)이 주어진다.

2.  첫째 줄에 코드1의 수행 횟수, 둘째 줄에 수행 횟수 다항식의 최고차항 차수를 출력한다.

3.  **수학, 구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
7
```

#### 실행결과 1

```py
49
2
```

<br>

### ⌨️ 문제 풀이

1.  바깥 반복문과 안쪽 반복문이 각각 `n` 번씩 독립적으로 실행되므로 코드1의 총 수행 횟수는 `n²` 번이다.

2.  이차식의 최고차항 차수는 `2` 다.

    ```py
    print(int(stdin.readline()) ** 2)
    print(2)
    ```

3.  `n` 이 최대 500,000이라 `n²` 은 32비트 정수 범위를 넘지만, 파이썬은 큰 정수를 자동 처리해 그대로 제곱하면 된다.

<br>

### 🖥 소스 코드

```py
from sys import stdin
print(int(stdin.readline()) ** 2)
print(2)
```

<br>

### 💾 느낀점

이중 반복문의 수행 횟수 n²과 차수 2를 출력하는 문제였다.
n의 최댓값이 커서 64비트 정수가 필요한 언어라면 자료형을 챙겨야 하지만 파이썬에서는 바로 제곱으로 끝났다.
