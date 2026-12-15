---
author: ["Jxun-h"]
title: "[BOJ] 4880 다음수 with Python"
date: "2026-12-15 20:43:10+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/4880" target="_blank">BOJ 4880 다음수</a>

<br>

### 💡 조건

1.  수열의 연속한 **세 항**이 주어진다.

2.  **등차수열(AP)** 인지 **등비수열(GP)** 인지 판단하고, **다음 항**을 출력한다.

3.  공차와 공비는 항상 0이 아닌 정수다.

4.  `0 0 0` 이 나오면 입력이 끝난다.

5.  **수학 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
4 7 10
2 6 18
0 0 0
```

#### 실행결과 1

```py
AP 13
GP 54
```

<br>

### ⌨️ 문제 풀이

1.  **두 간격이 같으면 등차수열**이다. 다음 항은 마지막 항에 공차를 더한 값이다.

    ```py
    if (b - a) == (c - b) and (b - a) != 0:
        print('AP', c + (b - a))
    ```

2.  아니면 등비수열이고, 공비는 `b / a` 다. 다음 항은 `c × 공비` 다.

    ```py
    print('GP', int(c * (b / a)))
    ```

3.  공차가 0인 경우를 등차수열에서 빼 둔 것은, 문제에서 **공차가 0이 아니라고** 했기 때문이다.

4.  공비를 실수로 구한 뒤 `int` 로 바꿨다.
    `c // a * b` 처럼 정수 연산만 쓰면 오차 걱정이 없다.

5.  세 수가 서로 다르다는 조건이 있어 두 경우 중 하나로 반드시 갈린다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

while 1:
    a, b, c = map(int, stdin.readline().rstrip().split())
    if a == 0 and b == 0 and c == 0:
        break
    else:
        if (b - a) == (c - b) and (b - a) != 0:
            print('AP', c + (b - a))
        else:
            print('GP', int(c * (b / a)))
```

<br>

### 💾 느낀점

두 간격을 비교하는 것만으로 등차와 등비가 갈려서, 판단 자체는 한 줄이었다.
공비를 실수로 계산한 부분은 값이 커지면 위험할 수 있어, 정수로 바꾸는 방법도 적어 두었다.
