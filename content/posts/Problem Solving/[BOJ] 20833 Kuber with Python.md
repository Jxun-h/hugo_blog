---
author: ["Jxun-h"]
title: "[BOJ] 20833 Kuber with Python"
date: "2026-12-16 09:02:30+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/20833" target="_blank">BOJ 20833 Kuber</a>

<br>

### 💡 조건

1.  한 변이 1부터 **N까지인 정육면체**를 각각 하나씩 만든다.

2.  필요한 **작은 정육면체의 총 개수**를 출력한다.

3.  N은 100 이하다.

4.  **수학 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
4
```

#### 실행결과 1

```py
100
```

#### 예제 2

```py
7
```

#### 실행결과 2

```py
784
```

<br>

### ⌨️ 문제 풀이

1.  한 변이 k인 정육면체에는 작은 정육면체가 **k³개** 들어간다.

2.  1부터 N까지 모두 더하면 된다.

    ```py
    for i in range(1, int(...) + 1):
        answer += i ** 3
    ```

3.  세제곱의 합은 **(1+2+...+N)²** 과 같다는 공식이 있어 반복 없이도 구할 수 있다.

4.  N이 100 이하라 반복으로 더해도 충분하다.

5.  스웨덴어 문제지만 식과 예제를 보면 조건이 분명하다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

answer = 0
for i in range(1, int(stdin.readline()) + 1):
    answer += i ** 3

print(answer)
```

<br>

### 💾 느낀점

세제곱의 합이 삼각수의 제곱과 같다는 공식을 떠올리면 한 줄로 줄어드는 문제였다.
범위가 작아 반복으로 더해도 되지만, 공식을 알고 쓰는지는 다른 이야기라 적어 두었다.
