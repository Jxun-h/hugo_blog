---
author: ["Jxun-h"]
title: "[BOJ] 10991 별 찍기 - 16 with Python"
date: "2026-12-09 16:50:25+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "문자열", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/10991" target="_blank">BOJ 10991 별 찍기 - 16</a>

<br>

### 💡 조건

1.  첫째 줄에 N이 주어진다. (1 ≤ N ≤ 100)

2.  예제를 보고 규칙을 유추해 별을 찍는다.

3.  `step` 번째 줄에는 **별이 `step` 개**, 별 사이마다 공백이 하나씩 들어간다.

4.  각 줄의 왼쪽에는 `N - step` 만큼의 공백이 들어간다.

5.  **구현, 문자열 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
1
```

#### 실행결과 1

```py
*
```

#### 예제 2

```py
2
```

#### 실행결과 2

```py
 *
* *
```

#### 예제 3

```py
3
```

#### 실행결과 3

```py
  *
 * *
* * *
```

#### 예제 4

```py
4
```

#### 실행결과 4

```py
   *
  * *
 * * *
* * * *
```

<br>

### ⌨️ 문제 풀이

1.  앞 문제와 달리 가운데가 비어 있지 않고 **별이 한 칸씩 띄어 쭉 들어간다.**

2.  별 사이의 공백은 `join` 으로 처리하면 개수를 셀 필요가 없다.

    ```py
    print(' ' * (n - step) + ' '.join(['*' for x in range(step)]))
    ```

3.  `['*' for x in range(step)]` 로 별 `step` 개를 만들고, `' '.join` 이 사이사이에만 공백을 넣어 준다.
    끝에 공백이 붙지 않는 것이 이 방식의 장점이다.

4.  앞 공백 `N - step` 은 앞 문제와 같은 식이다.

5.  줄마다 한 줄로 끝나서 조건 분기가 아예 없다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n = int(stdin.readline().rstrip())

for step in range(1, n + 1):
    print(' ' * (n - step) + ' '.join(['*' for x in range(step)]))
```

<br>

### 💾 느낀점

`join` 은 구분자를 사이에만 넣어 주기 때문에 이런 모양에 특히 잘 맞는다.
직접 공백을 더하면 마지막에 하나 남는 실수를 하기 쉬운데, 그 걱정을 안 해도 되는 점이 좋았다.
