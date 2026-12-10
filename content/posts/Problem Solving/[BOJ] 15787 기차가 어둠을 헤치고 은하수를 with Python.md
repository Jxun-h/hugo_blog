---
author: ["Jxun-h"]
title: "[BOJ] 15787 기차가 어둠을 헤치고 은하수를 with Python"
date: "2026-12-10 09:30:25+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "비트마스킹", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/15787" target="_blank">BOJ 15787 기차가 어둠을 헤치고 은하수를</a>

<br>

### 💡 조건

1.  기차 N대가 있고 각 기차에는 **좌석 20개**가 일렬로 있다.

2.  명령 M개가 주어진다. `1 i x` 는 i번 기차 x번 좌석에 승차, `2 i x` 는 하차다.

3.  `3 i` 는 모두 한 칸 뒤로 가고 20번 좌석의 사람은 하차, `4 i` 는 모두 한 칸 앞으로 가고 1번 좌석의 사람은 하차다.

4.  명령을 모두 처리한 뒤 **서로 다른 좌석 배치의 가짓수**를 출력한다.

5.  **구현, 비트마스킹 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
5 5
1 1 1
1 1 2
1 2 2
1 2 3
3 1
```

#### 실행결과 1

```py
2
```

<br>

### ⌨️ 문제 풀이

1.  좌석이 20개라 기차 한 대의 상태를 **20비트 정수 하나**로 나타낼 수 있다.

2.  승차는 해당 비트를 켜는 것이므로 OR 연산이다.

    ```py
    temp = 1 << (x - 1)
    bits[i - 1] = temp | bits[i - 1]
    ```

3.  하차는 그 비트만 끈 마스크를 만들어 AND 한다. 20비트가 모두 켜진 값에서 해당 비트를 뺀 것이 마스크다.

4.  뒤로 한 칸 미는 것은 **왼쪽 시프트**이고, 20비트를 넘어간 사람은 마스크로 잘라 낸다.

    ```py
    bits[i - 1] = bits[i - 1] << 1
    bits[i - 1] = temp & bits[i - 1]
    ```

5.  앞으로 한 칸 가는 것은 **오른쪽 시프트**이고, 1번 자리의 사람은 자연히 밀려 사라진다.

6.  마지막에 서로 다른 값의 개수를 세면 되는데, 집합에 넣어 가며 처음 보는 값만 세었다.

7.  명령의 종류는 **값의 개수**로 갈랐다. 1·2번 명령은 세 값, 3·4번 명령은 두 값이다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n, m = map(int, stdin.readline().split())
bits = [0 for _ in range(n)]
visited = set()

for _ in range(m):
    data = list(map(int, stdin.readline().rstrip().split()))

    if len(data) == 3:
        c, i, x = data

        if c == 1:
            temp = 1 << (x - 1)
            bits[i - 1] = temp | bits[i - 1]

        else:
            temp = 1 << 20
            temp -= 1
            temp -= (1 << x - 1)

            bits[i - 1] = temp & bits[i - 1]


    else:
        c, i = data

        if c == 3:
            bits[i - 1] = bits[i - 1] << 1
            temp = 1 << 20
            temp -= 1

            bits[i - 1] = temp & bits[i - 1]

        else:
            bits[i - 1] = bits[i - 1] >> 1


ans = 0
for i in bits:
    if i not in visited:
        visited.add(i)
        ans += 1

print(ans)
```

<br>

### 💾 느낀점

상태를 정수 하나로 줄이면 이동과 탑승이 전부 비트 연산으로 바뀌는 문제였다.
좌석 수가 20개로 고정이라는 조건이 곧 비트마스킹을 쓰라는 신호였다고 생각한다.
