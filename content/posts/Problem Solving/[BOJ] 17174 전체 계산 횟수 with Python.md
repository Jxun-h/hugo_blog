---
author: ["Jxun-h"]
title: "[BOJ] 17174 전체 계산 횟수 with Python"
date: "2026-12-15 19:58:10+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/17174" target="_blank">BOJ 17174 전체 계산 횟수</a>

<br>

### 💡 조건

1.  1달러 지폐 **N장**을 한 장씩 세면서 **M장마다 한 묶음**으로 만든다.

2.  만들어진 묶음도 다시 M개씩 묶으며, 더 이상 묶이지 않을 때까지 반복한다.

3.  **센 전체 횟수**를 출력한다.

4.  N은 100,000 이하, M은 2 이상 N 이하다.

5.  **수학 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
13 10
```

#### 실행결과 1

```py
14
```

#### 예제 2

```py
100 8
```

#### 실행결과 2

```py
113
```

<br>

### ⌨️ 문제 풀이

1.  처음에 N장을 모두 세고, 그다음에는 묶음을 센다.
    묶음 수는 `N // M`, 그다음은 `N // M²` 로 줄어든다.

2.  그래서 답은 **N + N//M + N//M² + ...** 이다.

    ```py
    result += n // m
    k = n // m
    while 1:
        if k >= m:
            result += k // m
            k = k // m
        else:
            break
    ```

3.  묶음이 M개보다 적어지면 더 묶을 수 없으므로 멈춘다.

4.  M이 1이면 영원히 줄지 않는데, 문제에서 **M ≥ 2** 를 보장한다.

5.  M으로 계속 나누므로 반복 횟수는 로그 수준이다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n, m = map(int, stdin.readline().rstrip().split())
result = n // 1
if m != 1:
    result += n // m
    k = n // m

    while 1:
        if k >= m:
            result += k // m
            k = k // m
        else:
            break
print(result)
```

<br>

### 💾 느낀점

묶음이 다시 묶인다는 설명을 수식으로 옮기면 M으로 계속 나눈 몫의 합이 된다.
M이 2 이상이라는 조건이 반복이 끝남을 보장해 주는 부분이라, 조건을 먼저 확인했다.
