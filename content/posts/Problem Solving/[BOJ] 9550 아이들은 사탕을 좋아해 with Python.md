---
author: ["Jxun-h"]
title: "[BOJ] 9550 아이들은 사탕을 좋아해 with Python"
date: "2026-12-15 21:12:10+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/9550" target="_blank">BOJ 9550 아이들은 사탕을 좋아해</a>

<br>

### 💡 조건

1.  아이 한 명이 행복하려면 **한 종류의 사탕을 K개 이상** 먹어야 한다.

2.  사탕 종류별 개수가 주어질 때, 초대할 수 있는 **아이의 최대 수**를 출력한다.

3.  **수학 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
2
3 2
4 5 7
3 8
4 5 7
```

#### 실행결과 1

```py
7
0
```

<br>

### ⌨️ 문제 풀이

1.  한 종류에서 만족시킬 수 있는 아이는 **그 개수를 K로 나눈 몫**만큼이다.

    ```py
    result += int(step2 // k)
    ```

2.  종류를 섞어 줄 수 없으므로 **종류별로 따로** 세어 더한다.

3.  남는 사탕은 다른 종류와 합칠 수 없어 버려진다.

4.  K보다 적게 남은 종류는 몫이 0이 되어 자연히 제외된다.

5.  테스트 케이스마다 합을 출력한다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

for step in range(int(stdin.readline().rstrip())):
    n, k = map(int, stdin.readline().rstrip().split())
    arr = map(int, stdin.readline().rstrip().split())
    result = 0
    for step2 in arr:
        result += int(step2 // k)
    print(result)
```

<br>

### 💾 느낀점

"한 종류만 먹는다"는 조건이 곧 종류별로 따로 세라는 뜻이어서, 나눗셈의 몫을 더하면 끝났다.
남는 사탕을 합칠 수 없다는 점만 확인하면 더 생각할 것이 없는 문제였다.
