---
author: ["Jxun-h"]
title: "[BOJ] 24266 알고리즘 수업 - 알고리즘의 수행 시간 5 with Python"
date: "2026-12-18 10:38:15+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/24266" target="_blank">BOJ 24266 알고리즘 수업 - 알고리즘의 수행 시간 5</a>

<br>

### 💡 조건

1.  `1` 부터 `n` 까지 삼중 반복문으로 `A[i] × A[j] × A[k]` 를 누적하는 `MenOfPassion` 알고리즘과 **n** (1 ≤ n ≤ 500,000)이 주어진다.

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
343
3
```

<br>

### ⌨️ 문제 풀이

1.  세 중첩 반복문이 모두 `1` 부터 `n` 까지 독립적으로 돌므로 코드1의 수행 횟수는 `n³` 번이다.

2.  삼차식의 최고차항 차수는 `3` 이다.

    ```py
    print(int(stdin.readline()) ** 3)
    print(3)
    ```

<br>

### 🖥 소스 코드

```py
from sys import stdin
print(int(stdin.readline()) ** 3)
print(3)
```

<br>

### 💾 느낀점

삼중 반복문의 수행 횟수 n³과 차수 3을 출력하는 문제였다.
시리즈가 거듭될수록 다항식의 차수가 하나씩 올라가는 흐름이 그대로 코드에 드러난다.
