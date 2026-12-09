---
author: ["Jxun-h"]
title: "[BOJ] 2751 수 정렬하기 2 with Python"
date: "2026-12-09 08:48:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "정렬", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/2751" target="_blank">BOJ 2751 수 정렬하기 2</a>

<br>

### 💡 조건

1.  N개의 수를 **오름차순으로 정렬**해 한 줄에 하나씩 출력한다.

2.  N은 **1,000,000 이하**이고 각 수의 절댓값은 1,000,000 이하이며 중복되지 않는다.

3.  **정렬 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
5
5
4
3
2
1
```

#### 실행결과 1

```py
1
2
3
4
5
```

<br>

### ⌨️ 문제 풀이

1.  알고리즘은 2750번과 똑같다. 달라지는 것은 **입출력**이다.
    100만 줄을 `input()` 으로 받으면 그것만으로 시간이 넘어간다.

2.  그래서 `sys.stdin.readline` 으로 받는다.

    ```py
    from sys import stdin

    for i in range(int(stdin.readline())):
        arr.append(int(stdin.readline()))
    ```

3.  출력도 마찬가지다. 100만 번 `print` 를 부르는 대신
    **한 번에 내보내는** 형태로 쓴다.

    ```py
    print(*sorted(arr), sep='\n')
    ```

4.  100만 줄짜리 입력을 넣어 보니 1초 안쪽으로 끝났다.
    파이썬의 `sort` 자체는 충분히 빠르고, 느려지는 곳은 거의 항상 입출력이다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

arr = []
for i in range(int(stdin.readline())):
    arr.append(int(stdin.readline()))

print(*sorted(arr), sep='\n')
```

<br>

### 💾 느낀점

같은 문제를 크기만 키운 것인데 **읽고 쓰는 방법**을 바꿔야 통과한다.
파이썬으로 PS를 할 때 가장 먼저 몸에 붙여야 할 습관인 것 같다.
