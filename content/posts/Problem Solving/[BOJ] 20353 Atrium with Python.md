---
author: ["Jxun-h"]
title: "[BOJ] 20353 Atrium with Python"
date: "2026-12-16 08:55:35+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "기하학", "수학", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/20353" target="_blank">BOJ 20353 Atrium</a>

<br>

### 💡 조건

1.  **넓이 a**인 정사각형 방을 둘러싸는 벽의 길이를 구한다.

2.  a는 10^18 이하다.

3.  **기하, 수학 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
64
```

#### 실행결과 1

```py
32.0
```

#### 예제 2

```py
1234
```

#### 실행결과 2

```py
140.51334456200237
```

<br>

### ⌨️ 문제 풀이

1.  한 변은 **√a** 이고, 둘레는 네 배다.

    ```py
    n = int(input()) ** 0.5
    print(n * 4)
    ```

2.  15610(Abbey Courtyard)·16600(Contemporary Art)과 같은 식이다.

3.  a가 10^18까지 가므로 실수 제곱근의 정밀도가 신경 쓰이지만,
    오차를 허용하는 문제라 그대로 통과한다.

4.  정확히 하려면 `math.isqrt` 로 정수 제곱근을 구해 보정할 수 있다.

<br>

### 🖥 소스 코드

```py
n = int(input()) ** 0.5
print(n * 4)
```

<br>

### 💾 느낀점

같은 식을 묻는 문제를 세 번째로 풀면서, 배경만 바꾼 문제들이 꽤 있다는 걸 다시 확인했다.
풀었던 식을 정리해 두면 이런 문제는 코드를 그대로 옮기는 것으로 끝난다.
