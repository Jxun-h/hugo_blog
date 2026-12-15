---
author: ["Jxun-h"]
title: "[BOJ] 14652 나는 행복합니다~ with Python"
date: "2026-12-15 19:26:30+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/14652" target="_blank">BOJ 14652 나는 행복합니다~</a>

<br>

### 💡 조건

1.  관중석이 **N행 M열**이고, 자리에는 0부터 차례로 번호가 매겨져 있다.

2.  잃어버린 자리 번호 K가 주어질 때 그 자리의 **좌표 (n, m)** 을 출력한다.

3.  N, M은 30,000 이하다.

4.  **수학 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
3 4 6
```

#### 실행결과 1

```py
1 2
```

#### 예제 2

```py
6 4 14
```

#### 실행결과 2

```py
3 2
```

<br>

### ⌨️ 문제 풀이

1.  번호가 0부터 **행 단위로 차례대로** 매겨져 있으므로,
    행 번호는 몫이고 열 번호는 나머지다.

    ```py
    print(k//m, k%m)
    ```

2.  한 행에 M개가 들어가므로 M으로 나눈다. N은 쓰이지 않는다.

3.  번호가 0부터 시작하고 좌표도 0부터 세므로 보정이 필요 없다.

4.  `divmod(k, m)` 으로 한 번에 구할 수도 있다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n, m, k = map(int, stdin.readline().rstrip().split())

print(k//m, k%m)
```

<br>

### 💾 느낀점

2차원 격자를 1차원 번호로 펴는 방식의 역변환이라, 몫과 나머지만 알면 끝났다.
입력으로 N이 주어지지만 쓰이지 않는다는 점이 오히려 한 번 더 확인하게 만들었다.
