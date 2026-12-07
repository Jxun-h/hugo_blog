---
author: ["Jxun-h"]
title: "[BOJ] 15723 n단 논법 with Python"
date: "2026-12-07 18:26:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "플로이드 워셜", "그래프 이론", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/15723" target="_blank">BOJ 15723 n단 논법</a>

<br>

### 💡 조건

1.  삼단논법이란 **전제 두 개와 결론 하나**로 이루어진 연역 논증이다.  
    n개의 전제가 있을 때 m개의 결론을 도출할 수 있다.

2.  첫째 줄에 정수 n(2 ≤ n ≤ 26)이 주어진다.

3.  둘째 줄부터 n개의 줄에 전제가 하나씩 주어진다.  
    전제는 모두 **`a is b`** 형식이며 a와 b는 서로 다른 임의의 **알파벳 소문자**다.

4.  모든 전제는 **"모든 a는 b이다"** 라는 의미다. "모든 b는 a이다"의 의미는 될 수 없다.

5.  n+2번째 줄에 정수 m(1 ≤ m ≤ 10)이 주어지고, 그다음 m개의 줄에 결론이 같은 형식으로 주어진다.

6.  결론이 참이면 **T**, 거짓이면 **F** 를 출력한다. **알 수 없는 경우도 거짓**이다.

7.  **플로이드 워셜, 그래프 이론 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
3
a is b
b is c
c is d
3
a is d
a is c
d is a
```

#### 실행결과 1

```py
T
T
F
```

<br>

### ⌨️ 문제 풀이

1.  "a는 b이다"를 **a에서 b로 가는 간선**으로 보면, 결론이 참인지는 **a에서 b로 갈 수 있는지**와 같다.

2.  전제는 한 방향이다. "모든 b는 a이다"는 성립하지 않으므로 **간선도 단방향**으로 넣는다.

    ```py
    graph[a][b] = 1
    ```

3.  알파벳 소문자는 26개뿐이라 `d` 로 문자 → 번호 사전을 만들고 **26 × 26 인접 행렬**을 쓴다.

    ```py
    d = {chr(97 + x): x for x in range(26)}
    ```

4.  입력이 `a is b` 형식이라 `' is '` 를 구분자로 잘라서 두 글자를 꺼낸다.

5.  연결 여부를 전파하는 데는 **플로이드 워셜**을 쓴다.  
    `i → k` 와 `k → j` 가 모두 있으면 `i → j` 도 있다.

    ```py
    if graph[i][k] and graph[k][j]:
        graph[i][j] = 1
    ```

6.  거리를 재는 게 아니라 **도달 여부만** 보면 되므로 `min` 없이 논리곱으로 충분하다.

7.  경유지 `k` 를 가장 바깥 반복에 두어야 전파가 끝까지 된다.

8.  정점이 26개뿐이라 세 겹 반복이 17,576번이면 끝난다. 크기 걱정이 전혀 없다.

9.  질의마다 `graph[a][b]` 를 보고 1이면 T, 아니면 F 를 출력한다. "알 수 없는 경우"도 0이라 자동으로 F 가 된다.

<br>

### 🖥 소스 코드

```py
from collections import deque
from sys import stdin

n = int(stdin.readline())
d = {chr(97 + x): x for x in range(26)}
graph = [[0] * 26 for _ in range(26)]

for _ in range(n):
    a, b = map(str, stdin.readline().rstrip().split(' is '))
    a, b = d[a], d[b]
    graph[a][b] = 1


for k in range(26):
    for i in range(26):
        for j in range(26):
            if graph[i][k] and graph[k][j]:
                graph[i][j] = 1


m = int(stdin.readline())
for _ in range(m):
    a, b = map(str, stdin.readline().rstrip().split(' is '))
    a, b = d[a], d[b]
    if graph[a][b]:
        print('T')
    else:
        print('F')
```

<br>

### 💾 느낀점

1.  삼단논법이라는 포장을 걷어내면 **도달 가능성 문제**였다.  
    "a는 b다"가 화살표라는 걸 알아차리는 순간 끝났다.

2.  정점이 알파벳 26개로 고정돼 있어서 **인접 행렬이 가장 편한** 경우였다.  
    이런 크기에서는 플로이드 워셜이 BFS 보다 코드가 훨씬 짧다.

3.  단방향이라는 조건이 지문에 명시돼 있었는데도 양방향으로 넣을 뻔했다.  
    "하지만 모든 b는 a이다의 의미는 될 수 없다"는 문장을 다시 읽고 고쳤다.

4.  "알 수 없는 경우도 거짓"이라는 조건이 친절했다.  
    세 가지 상태를 구분해야 했다면 훨씬 복잡해졌을 것이다.
