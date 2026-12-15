---
author: ["Jxun-h"]
title: "[BOJ] 1267 핸드폰 요금 with Python"
date: "2026-12-15 19:16:20+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/1267" target="_blank">BOJ 1267 핸드폰 요금</a>

<br>

### 💡 조건

1.  영식 요금제는 **30초마다 10원**, 민식 요금제는 **60초마다 15원**이다.

2.  29초 통화도 10원, 59초 통화도 15원처럼 **시작하는 순간 한 단위가 청구**된다.

3.  통화 시간 목록이 주어질 때 **더 싼 요금제와 그 금액**을 출력한다.

4.  같으면 둘 다 출력한다.

5.  **수학 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
3
40 40 40
```

#### 실행결과 1

```py
M 45 
```

#### 예제 2

```py
3
61 61 61
```

#### 실행결과 2

```py
Y M 90 
```

#### 예제 3

```py
2
61 10
```

#### 실행결과 3

```py
Y 40 
```

#### 예제 4

```py
2
60 65
```

#### 실행결과 4

```py
Y M 60 
```

<br>

### ⌨️ 문제 풀이

1.  한 통화의 요금은 **(시간 // 단위 + 1) × 가격** 이다.
    0초도 한 단위로 치기 때문에 1을 더한다.

    ```py
    y_p += 10 * (arr[step] // 30 + 1)
    m_p += 15 * (arr[step] // 60 + 1)
    ```

2.  통화마다 두 요금을 모두 구해 각각 누적한다.

3.  **통화 단위로 올림**해야 한다. 전체 시간을 합쳐서 계산하면 틀린다.

4.  두 값을 비교해 더 작은 쪽을, 같으면 둘 다 출력한다.

5.  출력은 `end=' '` 로 이어 찍어 줄 끝에 공백이 하나 남는다. 채점에는 영향이 없었다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n = int(stdin.readline().rstrip())
arr = list(map(int, stdin.readline().rstrip().split()))

y_p = 0
m_p = 0

for step in range(n):
    y_p += 10 * (arr[step] // 30 + 1)
    m_p += 15 * (arr[step] // 60 + 1)

if y_p == m_p:
    print('Y', end=' ')
    print('M', end=' ')
    print(y_p, end=' ')

elif y_p < m_p:
    print('Y', end=' ')
    print(y_p, end=' ')
else:
    print('M', end=' ')
    print(m_p, end=' ')
```

<br>

### 💾 느낀점

통화마다 올림한다는 점이 이 문제의 전부라, 합쳐서 계산하면 조용히 틀린다.
"29초도 10원"이라는 설명이 곧 `// 30 + 1` 이라는 것을 식으로 옮기는 연습이었다.
