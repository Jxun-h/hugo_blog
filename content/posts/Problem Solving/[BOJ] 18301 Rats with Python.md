---
author: ["Jxun-h"]
title: "[BOJ] 18301 Rats with Python"
date: "2026-12-15 20:10:05+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/18301" target="_blank">BOJ 18301 Rats</a>

<br>

### 💡 조건

1.  첫날 **n1마리**를 잡아 표시하고 풀어 준다.

2.  둘째 날 **n2마리**를 잡았는데 그중 **n12마리**에 표시가 있었다.

3.  **채프먼 추정량** `⌊(n1+1)(n2+1)/(n12+1) - 1⌋` 로 전체 개체 수를 추정해 출력한다.

4.  **수학 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
15 18 11
```

#### 실행결과 1

```py
24
```

<br>

### ⌨️ 문제 풀이

1.  식이 문제에 그대로 주어져 있으므로 옮겨 적으면 된다.

    ```py
    print(math.floor((n1+1) * (n2+1) / (n12+1) - 1))
    ```

2.  **내림**이므로 `math.floor` 를 썼다. 값이 양수라 `int` 로 바꿔도 같다.

3.  실수 나눗셈을 거치므로, 수가 아주 커지면 오차가 걱정된다.
    `(n1+1)*(n2+1) // (n12+1) - 1` 처럼 **정수 나눗셈**으로 쓰면 그 걱정이 없다.

4.  표본을 두 번 잡아 겹친 비율로 전체를 추정하는, 생태학에서 쓰는 방법이다.

<br>

### 🖥 소스 코드

```py
from sys import stdin
import math
n1, n2, n12 = map(int, stdin.readline().split())

print(math.floor((n1+1) * (n2+1) / (n12+1) - 1))
```

<br>

### 💾 느낀점

통계에서 쓰는 추정식을 그대로 옮기는 문제라 계산 자체는 간단했다.
내림이 들어간 식은 정수 나눗셈으로 바꿔 두는 편이 안전하다는 점만 짚고 넘어갔다.
