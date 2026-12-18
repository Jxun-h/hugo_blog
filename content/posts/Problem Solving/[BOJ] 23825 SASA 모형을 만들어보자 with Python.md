---
author: ["Jxun-h"]
title: "[BOJ] 23825 SASA 모형을 만들어보자 with Python"
date: "2026-12-18 10:28:05+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "사칙연산", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/23825" target="_blank">BOJ 23825 SASA 모형을 만들어보자</a>

<br>

### 💡 조건

1.  알파벳 S 모양 블록 **N개**와 알파벳 A 모양 블록 **M개**가 주어진다. (1 ≤ N, M ≤ 10⁹)

2.  SASA 모형 하나를 만들려면 S 블록 2개와 A 블록 2개가 필요하다.

3.  만들 수 있는 SASA 모형 개수의 최댓값을 출력한다.

4.  **수학, 사칙연산 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
4 5
```

#### 실행결과 1

```py
2
```

<br>

### ⌨️ 문제 풀이

1.  블록 개수 `n, m` 을 입력받는다.

2.  S 블록으로 만들 수 있는 최대 개수는 `n // 2`, A 블록으로 만들 수 있는 최대 개수는 `m // 2` 다.  
    두 재료가 모두 있어야 모형 하나가 완성되므로 둘 중 작은 값이 답이다.

    ```py
    print(min(n // 2, m // 2))
    ```

<br>

### 🖥 소스 코드

```py
from sys import stdin
n, m = map(int, stdin.readline().split())
print(min(n // 2, m // 2))
```

<br>

### 💾 느낀점

두 재료가 각각 2개씩 필요한 조합 문제라 각 몫의 최솟값만 구하면 끝났다.
N, M이 최대 10억이지만 몫 연산 한 번이라 범위를 신경 쓸 필요도 없었다.
