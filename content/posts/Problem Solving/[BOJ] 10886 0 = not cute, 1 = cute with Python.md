---
author: ["Jxun-h"]
title: "[BOJ] 10886 0 = not cute, 1 = cute with Python"
date: "2026-12-09 11:17:25+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/10886" target="_blank">BOJ 10886 0 = not cute / 1 = cute</a>

<br>

### 💡 조건

1.  N명이 준희가 귀여운지 아닌지 답한다. **0은 귀엽지 않다, 1은 귀엽다**는 뜻이다.

2.  귀엽다는 의견이 많으면 `Junhee is cute!`, 아니면 `Junhee is not cute!` 를 출력한다.

3.  1 ≤ N ≤ 101 이고 **N은 홀수**라 동점이 나오지 않는다.

4.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
3
1
0
0
```

#### 실행결과 1

```py
Junhee is not cute!
```

<br>

### ⌨️ 문제 풀이

1.  의견을 세는 대신 **1이면 더하고 0이면 빼는** 방식으로 하나의 값만 들고 간다.

    ```py
    if int(stdin.readline().rstrip()):
        result += 1
    else:
        result -= 1
    ```

2.  `int` 로 바꾼 값을 그대로 조건에 쓰면 1은 참, 0은 거짓이라 비교가 필요 없다.

3.  두 의견의 개수를 따로 세어 비교하는 것과 결과가 같지만 변수가 하나로 줄어든다.

4.  N이 홀수라 합이 0이 되는 일이 없다.
    그래서 양수인지만 보면 된다.

5.  맨 윗줄에 문자열이 하나 떠 있는데, 아무 데도 쓰이지 않아 동작에는 영향이 없다.

<br>

### 🖥 소스 코드

```py
"Junhee is not cute!"

from sys import stdin
result = 0
for step in range(int(stdin.readline().rstrip())):
    if int(stdin.readline().rstrip()):
        result += 1
    else:
        result -= 1
if result > 0:
    print("Junhee is cute!")
else:
    print("Junhee is not cute!")
```

<br>

### 💾 느낀점

"어느 쪽이 더 많은가"는 개수를 따로 세지 않고 **차이 하나만 들고 가도** 답이 나온다.
N이 홀수라는 조건이 동점 처리를 없애 주는데, 그런 조건은 읽을 때 표시해 두는 편이 좋다.
