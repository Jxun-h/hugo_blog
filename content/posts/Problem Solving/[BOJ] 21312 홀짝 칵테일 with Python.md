---
author: ["Jxun-h"]
title: "[BOJ] 21312 홀짝 칵테일 with Python"
date: "2026-12-18 09:50:15+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/21312" target="_blank">BOJ 21312 홀짝 칵테일</a>

<br>

### 💡 조건

1.  세 음료의 고유 번호 **A, B, C**가 주어지며, 적어도 하나 이상을 골라 곱한 값이 칵테일의 맛이다.

2.  맛이 **홀수**인 칵테일이 **짝수**인 칵테일보다 무조건 맛있고, 홀짝이 같으면 **값이 클수록** 맛있다.

3.  만들 수 있는 가장 맛있는 칵테일의 맛을 출력한다.

4.  **수학, 구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
2 3 5
```

#### 실행결과 1

```py
15
```

#### 예제 2

```py
11 33 99
```

#### 실행결과 2

```py
35937
```

#### 예제 3

```py
22 44 88
```

#### 실행결과 3

```py
85184
```

<br>

### ⌨️ 문제 풀이

1.  세 고유 번호를 `arr` 에 입력받고, 홀수 존재 여부를 표시할 `od = 0` 과 곱을 누적할 `ans = 1` 을 초기화한다.

2.  `arr` 를 순회하며 홀수(`arr[i] % 2 != 0`)가 나오면 `ans` 에 곱하고 `od = 1` 로 표시한다.  
    홀수가 하나라도 있다면 짝수를 섞는 순간 곱이 짝수가 되므로, **홀수만 전부 곱하는 것**이 최선이다.

    ```py
    for i in range(3):
        if arr[i] % 2 != 0:
            ans *= arr[i]
            od = 1
    ```

3.  `od` 가 참이면 홀수들의 곱 `ans` 를 출력한다.

4.  홀수가 하나도 없으면 어떻게 골라도 짝수이므로, 가장 큰 값인 세 수의 곱 `arr[0] * arr[1] * arr[2]` 를 출력한다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

arr = list(map(int, stdin.readline().split()))
od = 0
ans = 1

for i in range(3):
    if arr[i] % 2 != 0:
        ans *= arr[i]
        od = 1

if od:
    print(ans)
else:
    print(arr[0] * arr[1] * arr[2])
```

<br>

### 💾 느낀점

모든 부분집합을 다 만들지 않아도 홀수의 곱만 모으면 된다는 규칙이 바로 보였다.
세 수가 모두 짝수인 경우만 따로 처리하면 깔끔하게 풀리는 문제였다.
