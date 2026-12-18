---
author: ["Jxun-h"]
title: "[BOJ] 26307 Correct with Python"
date: "2026-12-18 11:10:20+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "사칙연산", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/26307" target="_blank">BOJ 26307 Correct</a>

<br>

### 💡 조건

1.  오전 9시(`9:00 AM`)에 시작한 대회에서 정답을 제출한 시각 **HH MM**이 주어진다. (9 ≤ HH ≤ 11, 0 ≤ MM ≤ 59)

2.  오답 패널티 없이 경과한 총 시간(분)을 출력한다.

3.  **수학, 사칙연산 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
9 0
```

#### 실행결과 1

```py
0
```

#### 예제 2

```py
11 59
```

#### 실행결과 2

```py
179
```

<br>

### ⌨️ 문제 풀이

1.  시각 `arr = [HH, MM]` 을 정수 리스트로 입력받는다.

2.  시작 시각이 9시 0분이므로 경과한 시간은 `(arr[0] - 9) * 60 + arr[1]` 분이다.

    ```py
    arr = list(map(int, sys.stdin.readline().split()))
    print((arr[0] - 9) * 60 + arr[1])
    ```

<br>

### 🖥 소스 코드

```py
import sys


arr = list(map(int, sys.stdin.readline().split()))
print((arr[0] - 9) * 60 + arr[1])
```

<br>

### 💾 느낀점

시(HH)에서 시작 시각 9를 빼 60을 곱하고 분(MM)을 더하면 끝나는 간단한 시간 환산 문제였다.
오답 패널티가 없다고 명시되어 있어 경과 시간만 그대로 계산했다.
