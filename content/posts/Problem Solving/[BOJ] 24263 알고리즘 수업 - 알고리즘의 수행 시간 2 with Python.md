---
author: ["Jxun-h"]
title: "[BOJ] 24263 알고리즘 수업 - 알고리즘의 수행 시간 2 with Python"
date: "2026-12-18 10:38:05+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "시뮬레이션", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/24263" target="_blank">BOJ 24263 알고리즘 수업 - 알고리즘의 수행 시간 2</a>

<br>

### 💡 조건

1.  `for i <- 1 to n` 단일 반복문으로 배열의 합을 구하는 `MenOfPassion` 알고리즘과 **n** (1 ≤ n ≤ 500,000)이 주어진다.

2.  첫째 줄에 코드1의 수행 횟수, 둘째 줄에 수행 횟수 다항식의 최고차항 차수를 출력한다.

3.  **구현, 시뮬레이션 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
7
```

#### 실행결과 1

```py
7
1
```

<br>

### ⌨️ 문제 풀이

1.  반복문이 `1` 부터 `n` 까지 한 번씩 돌므로 코드1의 수행 횟수는 그대로 `n` 번이다.

2.  일차식 `n` 의 최고차항 차수는 `1` 이다.

    ```py
    print(stdin.readline().rstrip())
    print(1)
    ```

3.  입력받은 문자열을 개행만 제거해 그대로 출력하고, 다음 줄에 `1` 을 출력한다.

<br>

### 🖥 소스 코드

```py
from sys import stdin
print(stdin.readline().rstrip())
print(1)
```

<br>

### 💾 느낀점

단일 반복문의 수행 횟수가 n이고 일차항의 차수가 1이라는 기본 복잡도 개념을 확인하는 문제였다.
정수로 변환할 필요도 없이 입력 문자열을 그대로 출력해 깔끔하게 마쳤다.
