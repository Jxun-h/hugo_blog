---
author: ["Jxun-h"]
title: "[BOJ] 2163 초콜릿 자르기 with Python"
date: "2026-12-15 20:15:20+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/2163" target="_blank">BOJ 2163 초콜릿 자르기</a>

<br>

### 💡 조건

1.  **N × M** 크기의 초콜릿을 **1 × 1 조각**으로 모두 쪼갠다.

2.  한 번에 한 조각을 골라 금을 따라 **두 개로** 쪼갤 수 있다.

3.  필요한 **최소 쪼개기 횟수**를 출력한다.

4.  **수학 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
2 2
```

#### 실행결과 1

```py
3
```

#### 예제 2

```py
1 1
```

#### 실행결과 2

```py
0
```

<br>

### ⌨️ 문제 풀이

1.  쪼갤 때마다 조각이 **정확히 하나씩** 늘어난다.

2.  처음 1조각에서 N × M 조각이 되어야 하므로, 필요한 횟수는 **N × M - 1** 이다.

    ```py
    print(n * m - 1)
    ```

3.  어디를 어떻게 쪼개든 횟수가 같다. **최소도 최대도 같은 값**이다.

4.  1 × 1이면 쪼갤 필요가 없어 0이 된다. 식이 그대로 처리한다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n, m = map(int, stdin.readline().rstrip().split())

print(n * m - 1)
```

<br>

### 💾 느낀점

어떻게 쪼개든 횟수가 같다는 것을 알아차리면 식이 한 줄로 끝난다.
"한 번에 조각이 하나 늘어난다"는 관찰이 이 문제의 전부였다.
