---
author: ["Jxun-h"]
title: "[BOJ] 2443 별 찍기 - 6 with Python"
date: "2026-12-15 17:35:20+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/2443" target="_blank">BOJ 2443 별 찍기 - 6</a>

<br>

### 💡 조건

1.  첫째 줄에 별 2×N-1개, 둘째 줄에 별 2×N-3개, ..., N번째 줄에 별 1개를 찍는다.

2.  별은 **가운데를 기준으로 대칭**이어야 한다.

3.  N은 1 이상 100 이하이다.

4.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
5
```

#### 실행결과 1

```py
*********
 *******
  *****
   ***
    *
     
```

<br>

### ⌨️ 문제 풀이

1.  5번 문제(2442)를 **위아래로 뒤집은** 모양이다. 별이 2개씩 줄어든다.

2.  첫 줄의 별 개수를 먼저 구해 둔다. 1에서 시작해 N-1번 2씩 더하면 2N-1이 된다.

    ```py
    stars = 1
    for step in range(n-1):
        stars += 2
    ```

3.  그다음 `step` 을 N부터 줄여 가며 앞 공백 `n - step` 개와 별 `stars` 개를 찍고
    `stars` 에서 2를 뺀다.

4.  `reversed(range(n+1))` 로 돌려 `step` 이 0인 경우까지 한 번 더 들어간다.
    그 줄은 별 개수가 음수가 되어 **공백만 남은 줄**이 뒤에 붙는다.
    백준은 줄 끝 공백과 마지막 빈 줄을 따지지 않으므로 그대로 통과했다.

5.  첫 줄의 별 개수는 `2 * n - 1` 로 바로 구할 수도 있다. 반복으로 더해 간 것은 규칙을 그대로 옮긴 것이다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n = int(stdin.readline().rstrip())

stars = 1
for step in range(n-1):
    stars += 2

for step in reversed(range(n+1)):
    print(' ' * (n - step) + '*' * stars)
    stars -= 2
```

<br>

### 💾 느낀점

5번을 뒤집는 것이라 금방 될 줄 알았는데 시작 별 개수를 구하는 데서 한 번 멈췄다.
반복 범위를 한 칸 넉넉히 잡아도 통과했지만, 출력에 군더더기가 남는다는 점은 눈에 걸린다.
