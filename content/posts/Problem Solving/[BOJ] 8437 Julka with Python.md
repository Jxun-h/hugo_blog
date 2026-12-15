---
author: ["Jxun-h"]
title: "[BOJ] 8437 Julka with Python"
date: "2026-12-15 21:00:05+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/8437" target="_blank">BOJ 8437 Julka</a>

<br>

### 💡 조건

1.  두 사람이 가진 사과의 **합 n**과 **차 m**이 주어진다.

2.  각자 몇 개씩 가졌는지 **많은 쪽부터** 두 줄로 출력한다.

3.  수가 매우 클 수 있다.

4.  **수학 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
10
2
```

#### 실행결과 1

```py
6
4
```

<br>

### ⌨️ 문제 풀이

1.  합이 n, 차가 m이면 두 수는 **(n+m)/2** 와 **(n-m)/2** 다.

2.  제출한 코드는 작은 쪽을 먼저 구하고 거기에 차를 더해 큰 쪽을 만들었다.

    ```py
    s = (n-m) // 2
    print(s + m)
    print(s)
    ```

3.  답이 항상 정수로 떨어지는 입력만 주어지므로 `//` 를 써도 값이 깎이지 않는다.

4.  수가 매우 커질 수 있는데, 파이썬은 자릿수 제한이 없어 그대로 계산된다.

5.  4299(AFC 윔블던)와 같은 식인데, 그쪽은 불가능한 입력도 주어져 검사가 필요했다.

<br>

### 🖥 소스 코드

```py
from sys import stdin
n = int(stdin.readline().rstrip())
m = int(stdin.readline().rstrip())

s = (n-m) // 2
print(s + m)
print(s)
```

<br>

### 💾 느낀점

합과 차로 두 수를 복원하는 기본 문제인데, 큰 수가 들어온다는 점만 달랐다.
앞서 푼 비슷한 문제와 달리 예외 처리가 없어서, 조건을 읽고 나니 두 줄로 끝났다.
