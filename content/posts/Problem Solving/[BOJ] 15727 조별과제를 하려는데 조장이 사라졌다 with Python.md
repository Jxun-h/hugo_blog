---
author: ["Jxun-h"]
title: "[BOJ] 15727 조별과제를 하려는데 조장이 사라졌다 with Python"
date: "2026-12-15 19:36:30+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/15727" target="_blank">BOJ 15727 조별과제를 하려는데 조장이 사라졌다</a>

<br>

### 💡 조건

1.  1분에 **1에서 5까지의 거리**를 이동할 수 있다.

2.  거리 **L**이 주어질 때 **최소 몇 분**이 걸리는지 출력한다.

3.  L은 1,000,000 이하다.

4.  **수학 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
12
```

#### 실행결과 1

```py
3
```

<br>

### ⌨️ 문제 풀이

1.  가장 빠르려면 매분 **5씩** 가면 된다.

2.  그래서 답은 `L / 5` 를 **올림**한 값이다.

    ```py
    print(math.ceil(int(stdin.readline().rstrip()) / 5))
    ```

3.  마지막 1분에는 5보다 적게 가도 되므로 올림이 맞다.

4.  `math.ceil` 대신 `(L + 4) // 5` 로 쓰면 실수를 거치지 않는다.
    L이 커질 때는 그쪽이 안전하다.

<br>

### 🖥 소스 코드

```py
from sys import stdin
import math
print(math.ceil(int(stdin.readline().rstrip()) / 5))
```

<br>

### 💾 느낀점

"1에서 5까지"라는 조건이 결국 5로 나눈 올림이라는 뜻이어서, 문장을 식으로 옮기는 것이 전부였다.
실수 나눗셈 뒤 올림은 값이 아주 커지면 어긋날 수 있어, 정수 연산을 쓰는 습관이 낫다.
