---
author: ["Jxun-h"]
title: "[BOJ] 11006 남욱이의 닭장 with Python"
date: "2026-12-15 19:11:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "사칙연산", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/11006" target="_blank">BOJ 11006 남욱이의 닭장</a>

<br>

### 💡 조건

1.  닭은 다리가 **2개**인데, 일부는 다리를 하나 잃어 **1개**가 되었다.

2.  모든 닭의 **다리 수의 합 N** 과 **닭의 수 M** 이 주어진다.

3.  다리가 잘린 닭의 수와 멀쩡한 닭의 수를 출력한다.

4.  **수학, 사칙연산 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
2
5 3
7 5
```

#### 실행결과 1

```py
1 2
3 2
```

<br>

### ⌨️ 문제 풀이

1.  닭이 전부 멀쩡하다면 다리는 **2M개**여야 한다.

2.  실제 다리가 N개이므로 **모자란 수 `2M - N` 이 다리를 잃은 닭의 수**다.
    한 마리당 다리 하나씩만 잃었기 때문이다.

    ```py
    print('{} {}'.format((b * 2 - a), b - (b * 2 - a)))
    ```

3.  멀쩡한 닭은 전체에서 그 수를 뺀 값이다.

4.  연립방정식 `U + T = M`, `U + 2T = N` 을 풀어도 같은 식이 나온다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

for step in range(int(stdin.readline().rstrip())):
    a, b = map(int, stdin.readline().rstrip().split())
    print('{} {}'.format((b * 2 - a), b - (b * 2 - a)))
```

<br>

### 💾 느낀점

연립방정식으로 세우려다가, "전부 멀쩡했다면"을 기준으로 생각하니 뺄셈 한 번으로 끝났다.
기준 상태를 정해 두고 차이를 보는 방식은 이런 문제에서 거의 항상 통한다.
