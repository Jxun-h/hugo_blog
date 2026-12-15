---
author: ["Jxun-h"]
title: "[BOJ] 7523 Gauß with Python"
date: "2026-12-15 20:54:20+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/7523" target="_blank">BOJ 7523 Gauß</a>

<br>

### 💡 조건

1.  정수 **n**과 **m**이 주어진다.

2.  n부터 m까지 모든 정수의 **합**을 출력한다.

3.  출력에 `Scenario #i:` 와 빈 줄이 들어간다.

4.  **수학 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
3
1 100
-11 10
-89173 938749341
```

#### 실행결과 1

```py
Scenario #1:
5050

Scenario #2:
-11

Scenario #3:
440625159107385260
```

<br>

### ⌨️ 문제 풀이

1.  등차수열의 합 공식 `(항의 개수) × (첫 항 + 끝 항) / 2` 를 쓴다.

2.  항의 개수는 `m - n + 1` 개다.

    ```py
    print('Scenario #{}:\n{}\n'.format(step + 1, (b - a + 1) * (a + b) // 2))
    ```

3.  범위가 매우 커서 **반복으로 더하면 끝나지 않는다.** 공식이 필수다.

4.  곱한 뒤 나누므로 `//` 로도 값이 정확히 떨어진다.
    개수와 합 중 하나는 반드시 짝수이기 때문이다.

5.  음수도 주어지므로 합이 음수가 될 수 있다. 공식은 그대로 통한다.

6.  출력 형식의 줄바꿈을 `format` 안에 넣어 한 번의 `print` 로 처리했다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

for step in range(int(stdin.readline().rstrip())):
    a, b = map(int, stdin.readline().rstrip().split())
    print('Scenario #{}:\n{}\n'.format(step + 1, (b - a + 1) * (a + b) // 2))
```

<br>

### 💾 느낀점

가우스 일화를 소재로 한 문제답게 공식을 쓰라는 의도가 분명했다.
음수 구간도 들어오는데 같은 공식이 그대로 통한다는 점을 확인하고 넘어갔다.
