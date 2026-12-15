---
author: ["Jxun-h"]
title: "[BOJ] 9469 폰 노이만 with Python"
date: "2026-12-15 21:12:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/9469" target="_blank">BOJ 9469 폰 노이만</a>

<br>

### 💡 조건

1.  길이 **D**인 철로 양 끝에서 기차 두 대가 **속도 A, B**로 마주 보고 출발한다.

2.  파리가 **속도 F**로 두 기차 사이를 왔다 갔다 한다.

3.  두 기차가 충돌할 때까지 **파리가 이동한 거리**를 출력한다.

4.  테스트 케이스 번호와 함께 출력한다.

5.  **수학 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
5
1 250 10 15 20
2 10.7 3.5 4.7 5.5
3 523.7 15.3 20.7 33.3
4 1000 30 30 50
5 500 15 15 25
```

#### 실행결과 1

```py
1 200.000000
2 7.176829
3 484.422500
4 833.333333
5 416.666667
```

<br>

### ⌨️ 문제 풀이

1.  파리의 경로를 급수로 더할 필요가 없다. **날아다닌 시간**만 구하면 된다.

2.  두 기차가 다가오는 속도는 **A + B**이므로 충돌까지 걸리는 시간은 `D / (A + B)` 다.

3.  그 시간 동안 파리가 간 거리는 **시간 × F** 다.

    ```py
    time = d / (a + b)
    result = time * f
    ```

4.  14924(폰 노이만과 파리)와 같은 문제인데, 속도가 서로 다르고 실수로 주어진다는 점이 다르다.

5.  출력에 테스트 케이스 번호가 함께 들어가므로 형식을 맞춰 찍었다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

# 기차가 만날 때까지만 파리는 날면 된다

for step in range(int(stdin.readline().rstrip())):
    n, d, a, b, f = list(stdin.readline().rstrip().split())
    n, d, a, b, f = int(n), float(d), float(a), float(b), float(f)
    time = d / (a + b)
    result = time * f

    print('%d %f' % (n, result))
```

<br>

### 💾 느낀점

같은 일화를 소재로 한 문제를 두 번째로 풀어서, 접근은 바로 떠올랐다.
무한 급수로 풀려는 쪽과 시간을 먼저 구하는 쪽의 차이가 문제의 주제라 기억에 잘 남는다.
