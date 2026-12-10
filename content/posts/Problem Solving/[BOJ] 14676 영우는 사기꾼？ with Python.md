---
author: ["Jxun-h"]
title: "[BOJ] 14676 영우는 사기꾼？ with Python"
date: "2026-12-10 09:18:10+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "위상정렬", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/14676" target="_blank">BOJ 14676 영우는 사기꾼?</a>

<br>

### 💡 조건

1.  건물 종류 N, 건물 사이 관계 M, 게임 정보 K가 주어진다. (1 ≤ N, M, K ≤ 100,000)

2.  관계 `X Y` 는 **X를 건설해야 Y를 건설할 수 있다**는 뜻이다.

3.  게임 정보는 `1 a`(a번 건물 1개 건설) 또는 `2 a`(a번 건물 1개 파괴) 다.

4.  건설할 수 없는 건물을 짓거나 지은 적 없는 건물이 파괴되면 `Lier!`, 끝까지 정상이면 `King-God-Emperor` 를 출력한다.

5.  **구현, 위상정렬 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
4 4 5
1 2
1 3
2 4
3 4
1 1
1 2
1 3
2 1
1 4
```

#### 실행결과 1

```py
King-God-Emperor
```

#### 예제 2

```py
3 2 2
1 2
2 3
1 1
2 2
```

#### 실행결과 2

```py
Lier!
```

#### 예제 3

```py
3 2 5
1 2
2 3
1 1
1 2
1 2
2 2
1 3
```

#### 실행결과 3

```py
King-God-Emperor
```

<br>

### ⌨️ 문제 풀이

1.  "지을 수 있는가" 는 **선행 건물 중 아직 안 지어진 것이 하나라도 있는가**로 판단할 수 있다.
    그래서 건물마다 **남은 선행 조건의 수**를 들고 다녔다.

    ```py
    graph[a].append(b)
    ind[b] += 1
    ```

2.  건설 명령이 오면 그 건물의 남은 선행 조건이 0인지 먼저 본다. 0이 아니면 거짓말이다.

3.  건물을 **처음 하나 지었을 때만** 그 건물이 영향을 주는 건물들의 선행 조건을 하나씩 줄인다.
    같은 건물을 더 지어도 조건이 또 풀리지는 않기 때문이다.

    ```py
    build[structure] += 1
    if build[structure] == 1:
        for i in graph[structure]:
            ind[i] -= 1
    ```

4.  파괴 명령은 그 건물이 하나도 없으면 거짓말이고, 있으면 하나 줄인다.

5.  **마지막 하나가 파괴되어 0이 되는 순간** 다시 선행 조건을 되돌려 놓아야 한다.

6.  거짓말을 찾으면 바로 출력하고 `exit()` 으로 끝낸다. 끝까지 통과하면 정상이다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n, m, k = map(int, stdin.readline().split())
ind = [0 for _ in range(n + 1)]
build = [0 for _ in range(n + 1)]
graph = [[] for _ in range(n + 1)]

for _ in range(m):
    a, b = map(int, stdin.readline().split())
    graph[a].append(b)
    ind[b] += 1

for _ in range(k):
    command, structure = map(int, stdin.readline().split())
    if command == 1:
        if ind[structure] > 0:
            print('Lier!')
            exit()
        build[structure] += 1
        if build[structure] == 1:
            for i in graph[structure]:
                ind[i] -= 1

    elif command == 2:
        if build[structure] <= 0:
            print('Lier!')
            exit()
        else:
            build[structure] -= 1
            if build[structure] == 0:
                for i in graph[structure]:
                    ind[i] += 1

print('King-God-Emperor')
```

<br>

### 💾 느낀점

위상정렬의 진입 차수를 그대로 쓰되, 건설과 파괴로 값이 오르내린다는 점이 이 문제의 특징이었다.
개수가 1이 되는 순간과 0이 되는 순간에만 조건이 움직인다는 걸 정리하고 나니 코드가 짧아졌다.
