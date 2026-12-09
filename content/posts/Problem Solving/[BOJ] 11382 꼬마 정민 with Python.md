---
author: ["Jxun-h"]
title: "[BOJ] 11382 꼬마 정민 with Python"
date: "2026-12-09 17:05:10+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "수학", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/11382" target="_blank">BOJ 11382 꼬마 정민</a>

<br>

### 💡 조건

1.  첫 줄에 A, B, C가 공백을 사이에 두고 주어진다. (1 ≤ A, B, C ≤ 10<sup>12</sup>)

2.  **A+B+C** 를 출력한다.

3.  **구현, 수학 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
77 77 7777
```

#### 실행결과 1

```py
7931
```

<br>

### ⌨️ 문제 풀이

1.  한 줄을 잘라 정수로 바꾼 뒤 모두 더하면 된다.

    ```py
    print(sum(list(map(int, stdin.readline().split()))))
    ```

2.  값이 10<sup>12</sup> 까지라 다른 언어였다면 자료형을 신경 써야 하지만, 파이썬 정수는 자릿수 제한이 없어 그대로 더해도 된다.

3.  세 값을 따로 받아 더하는 것과 결과가 같지만, `sum` 을 쓰면 개수가 늘어도 코드를 고칠 일이 없다.

<br>

### 🖥 소스 코드

```py
from sys import stdin
print(sum(list(map(int, stdin.readline().split()))))
```

<br>

### 💾 느낀점

큰 수를 다루는 문제인데 파이썬에서는 할 일이 없다는 것이 이 문제의 요점이었다.
다른 언어로 풀었다면 자료형을 먼저 확인했을 자리라는 점만 기억해 두면 될 것 같다.
