---
author: ["Jxun-h"]
title: "[BOJ] 13623 Zero or One with Python"
date: "2026-12-09 17:24:20+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/13623" target="_blank">BOJ 13623 Zero or One</a>

<br>

### 💡 조건

1.  세 사람 A, B, C가 각각 0 또는 1을 낸다.

2.  **혼자만 다른 값을 낸 사람**이 승자다.

3.  승자가 있으면 `A`·`B`·`C` 중 하나를, 없으면 `*` 를 출력한다.

4.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
1 1 0
```

#### 실행결과 1

```py
C
```

#### 예제 2

```py
0 0 0
```

#### 실행결과 2

```py
*
```

#### 예제 3

```py
1 0 0
```

#### 실행결과 3

```py
A
```

<br>

### ⌨️ 문제 풀이

1.  경우의 수가 2<sup>3</sup> = 8 뿐이라 **모든 경우를 그대로 나열**하는 방법을 택했다.

2.  입력에서 공백을 지워 세 글자짜리 문자열로 만들면 비교가 간단해진다.

    ```py
    data = stdin.readline().rstrip().replace(' ', '')
    ```

3.  A가 이기는 경우는 `100` 과 `011` 두 가지, B는 `010` 과 `101`, C는 `001` 과 `110` 이다.

4.  남는 두 가지(`000`, `111`)는 승자가 없으므로 `*` 를 출력한다.

5.  세 값의 합이 1이면 1을 낸 사람이, 2면 0을 낸 사람이 승자라는 식으로도 풀 수 있지만,
    경우가 여덟 가지뿐이라 나열하는 쪽이 읽기에 더 분명했다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

data = stdin.readline().rstrip().replace(' ', '')
if data == '100' or data == '011':
    print('A')
elif data == '010' or data == '101':
    print('B')
elif data == '001' or data == '110':
    print('C')
else:
    print('*')
```

<br>

### 💾 느낀점

조건을 식으로 줄이는 것과 경우를 나열하는 것 중에서 나열을 골랐다.
경우의 수가 적을 때는 식으로 줄이는 것이 꼭 좋은 선택은 아닌 것 같다.
