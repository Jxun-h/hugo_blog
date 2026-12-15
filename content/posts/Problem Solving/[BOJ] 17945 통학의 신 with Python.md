---
author: ["Jxun-h"]
title: "[BOJ] 17945 통학의 신 with Python"
date: "2026-12-15 20:04:20+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/17945" target="_blank">BOJ 17945 통학의 신</a>

<br>

### 💡 조건

1.  이차방정식 **x² + 2Ax + B = 0** 의 근을 구한다.

2.  근이 두 개면 **작은 것부터**, 중근이면 하나만 출력한다.

3.  **수학 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
2 3
```

#### 실행결과 1

```py
-3 -1
```

#### 예제 2

```py
1 -8
```

#### 실행결과 2

```py
-4 2
```

#### 예제 3

```py
1 1
```

#### 실행결과 3

```py
-1
```

<br>

### ⌨️ 문제 풀이

1.  완전제곱식으로 정리하면 `(x + A)² = A² - B` 이므로,
    근은 **-A ± √(A² - B)** 다.

2.  제출한 코드는 공식을 쓰지 않고 **가능한 x를 모두 대입해** 찾았다.

    ```py
    for x in range(-1000, 1000, 1):
        if x ** 2 + 2 * a * x + b == 0:
            arr.append(x)
    ```

3.  근이 정수로 떨어지고 범위가 제한돼 있어 이 방법이 통한다.

4.  **중근이면 x가 한 번만 걸리므로** 자동으로 하나만 출력된다.
    조건을 따로 둘 필요가 없다.

5.  작은 x부터 확인하므로 결과도 오름차순으로 담긴다.

6.  공식을 쓰면 제곱근 때문에 실수 오차를 신경 써야 하는데, 대입은 **정수 비교**라 그 걱정이 없다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

a, b = map(int, stdin.readline().rstrip().split())
arr = []
for x in range(-1000, 1000, 1):
    if x ** 2 + 2 * a * x + b == 0:
        arr.append(x)

print(' '.join(map(str, arr)))
```

<br>

### 💾 느낀점

근의 공식을 쓰면 제곱근 처리가 따라오는데, 범위가 작아 전부 대입하는 쪽이 오히려 안전했다.
중근 처리가 저절로 되는 것도 대입 방식의 덤이었다.
