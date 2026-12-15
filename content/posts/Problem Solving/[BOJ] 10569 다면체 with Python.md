---
author: ["Jxun-h"]
title: "[BOJ] 10569 다면체 with Python"
date: "2026-12-15 19:05:10+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/10569" target="_blank">BOJ 10569 다면체</a>

<br>

### 💡 조건

1.  볼록다면체에서 **(꼭짓점) - (모서리) + (면) = 2** 가 성립한다.

2.  꼭짓점 수 V와 모서리 수 E가 주어질 때 **면의 수**를 출력한다.

3.  테스트 케이스가 여러 개 주어진다.

4.  **수학 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
2
8 12
4 6
```

#### 실행결과 1

```py
6
4
```

<br>

### ⌨️ 문제 풀이

1.  오일러의 다면체 정리를 면에 대해 풀면 `F = 2 - V + E` 다.

    ```py
    print(2 - v + e)
    ```

2.  문제에 식이 그대로 적혀 있어 **옮기기만 하면** 된다.

3.  테스트 케이스마다 한 줄씩 출력한다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

for step in range(int(stdin.readline().rstrip())):
    v, e = map(int, stdin.readline().rstrip().split())
    print(2 - v + e)
```

<br>

### 💾 느낀점

공식이 문제에 적혀 있어서 이항 한 번이 전부였다.
오일러 공식을 외우고 있지 않아도 풀리도록 문제가 친절하게 적어 둔 경우였다.
