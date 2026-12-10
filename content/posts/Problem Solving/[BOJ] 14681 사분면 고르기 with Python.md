---
author: ["Jxun-h"]
title: "[BOJ] 14681 사분면 고르기 with Python"
date: "2026-12-10 09:18:15+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/14681" target="_blank">BOJ 14681 사분면 고르기</a>

<br>

### 💡 조건

1.  첫 줄에 정수 x, 다음 줄에 정수 y가 주어진다. (−1000 ≤ x, y ≤ 1000, 둘 다 0이 아니다)

2.  점 (x, y)가 속한 **사분면 번호**를 출력한다.

3.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
12
5
```

#### 실행결과 1

```py
1
```

#### 예제 2

```py
9
-13
```

#### 실행결과 2

```py
4
```

<br>

### ⌨️ 문제 풀이

1.  두 좌표의 **부호 조합 네 가지**를 그대로 옮기면 된다.

2.  둘 다 양수면 1사분면, x만 양수면 4사분면, y만 양수면 2사분면, 나머지가 3사분면이다.

    ```py
    if x > 0 and y > 0:
        print(1)
    elif x > 0 > y:
        print(4)
    elif x < 0 < y:
        print(2)
    else:
        print(3)
    ```

3.  `x > 0 > y` 는 `x > 0 and 0 > y` 와 같은 연쇄 비교다. 조건이 한눈에 들어온다.

4.  좌표가 0이 되는 경우는 주어지지 않으므로 축 위에 있는 점은 생각하지 않아도 된다.

<br>

### 🖥 소스 코드

```py
import sys
ipt = sys.stdin.readline
x, y = int(ipt()), int(ipt())

if x > 0 and y > 0:
    print(1)
elif x > 0 > y:
    print(4)
elif x < 0 < y:
    print(2)
else:
    print(3)
```

<br>

### 💾 느낀점

부호만 보면 되는 문제라 조건문의 모양을 어떻게 적을지가 전부였다.
연쇄 비교를 쓰면 두 조건을 붙여 쓸 수 있어 사분면처럼 부호가 엇갈리는 경우에 잘 맞는다.
