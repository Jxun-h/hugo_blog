---
author: ["Jxun-h"]
title: "[BOJ] 7568 덩치 with Python"
date: "2026-12-15 18:46:15+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "브루트포스", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/7568" target="_blank">BOJ 7568 덩치</a>

<br>

### 💡 조건

1.  사람마다 **몸무게와 키**가 주어진다.

2.  두 값이 **모두 큰** 사람만 "덩치가 더 크다"고 본다.

3.  자신보다 큰 사람이 k명이면 등수는 **k+1** 이다. 등수를 입력 순서대로 출력한다.

4.  **구현, 브루트포스 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
5
55 185
58 183
88 186
60 175
46 155
```

#### 실행결과 1

```py
2 2 1 2 5 
```

<br>

### ⌨️ 문제 풀이

1.  N이 크지 않아 **모든 쌍을 비교**해도 된다.

2.  등수를 1로 시작해 두고, 자기보다 큰 사람을 만날 때마다 1씩 올린다.

    ```py
    if wi > wj and hi > hj:
        arr[j][0] += 1
    ```

3.  위 코드는 i가 j보다 크면 **j의 등수를 올리는** 방향으로 썼다.
    반대로 "나보다 큰 사람을 세는" 방향으로 써도 결과는 같다.

4.  몸무게와 키가 **둘 다** 커야 하므로 `and` 로 묶는다.
    하나만 크면 서로 비교할 수 없는 관계다.

5.  같은 등수가 여러 명 나올 수 있는데, 세는 방식이 그 경우를 자연히 처리한다.

6.  출력은 입력 순서대로여야 해서 리스트에 등수를 담아 둔 뒤 그대로 찍었다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

arr = []
n = int(stdin.readline())

for i in range(n):
    a, b = map(int, stdin.readline().split())
    arr.append([1, a, b])

for i in range(n):
    wi, hi = arr[i][1:]
    for j in range(n):
        if i != j:
            wj, hj = arr[j][1:]
            if wi > wj and hi > hj:
                arr[j][0] += 1

for i in arr:
    print(i[0], end=' ')
```

<br>

### 💾 느낀점

등수를 "나보다 큰 사람 수 + 1"로 정의해 준 덕분에 정렬 없이 세는 것만으로 끝났다.
두 값이 모두 커야 한다는 조건 때문에 비교할 수 없는 쌍이 생기고, 그래서 같은 등수가 여럿 나온다는 점이 재미있었다.
