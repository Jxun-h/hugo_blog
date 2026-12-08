---
author: ["Jxun-h"]
title: "[BOJ] 16208 귀찮음 with Python"
date: "2026-12-08 19:42:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "그리디 알고리즘", "정렬", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/16208" target="_blank">BOJ 16208 귀찮음</a>

<br>

### 💡 조건

1.  길이가 a1 + … + an인 막대 하나를 잘라 길이 a1 … an인 막대 n개를 만든다.

2.  길이 x+y인 막대를 x와 y로 자를 때 **x × y**의 비용이 든다.

3.  n개의 막대를 전부 얻는 **최소 비용**을 출력한다.

4.  n은 500,000 이하이고 ai는 101 이하이다.

5.  **그리디 알고리즘, 정렬 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
4
3 5 4 2
```

#### 실행결과 1

```py
71
```

#### 예제 2

```py
10
12 43 22 51 2 55 8 21 98 50
```

#### 실행결과 2

```py
55164
```

<br>

### ⌨️ 문제 풀이

1.  자르는 과정을 거꾸로 보면 **두 막대를 붙이는 과정**이고, 붙이는 비용은 두 길이의 곱이다.

2.  그래서 정렬해 `deque` 에 담고 **앞에서 두 개씩 꺼내 합치면서** 그 곱을 더했다.
    합친 막대는 뒤에 붙인다. 합은 점점 커지므로 대체로 정렬이 유지된다.

    ```py
    a, b = stack.pop(), need_stick.popleft()
    data = a * b
    need_stick.append(a + b)
    ans += data
    ```

3.  사실 이 비용 구조에서는 **합치는 순서가 총비용을 바꾸지 않는다.**
    어떤 순서로 붙이든 두 막대 ai와 aj는 **정확히 한 번** 서로 곱해지기 때문이다.
    그래서 총비용은 모든 쌍의 곱의 합, 즉 `(전체합² - 제곱합) / 2` 과 같다.

4.  예제 1의 `3 5 4 2` 로 확인해 보면 전체합이 14, 제곱합이 54라
    (196 - 54) / 2 = 71 로 답과 같다.

5.  n이 50만이어도 한 번씩만 꺼내고 넣으므로 0.3초 안쪽이었다.

<br>

### 🖥 소스 코드

```py
from sys import stdin
from collections import deque

n = int(stdin.readline())
need_stick = deque()
need_stick.extend(sorted(list(map(int, stdin.readline().split()))))
stack = []
ans = 0


while need_stick:
    if not stack:
        stack.append(need_stick.popleft())
    elif stack and need_stick:
        a, b = stack.pop(), need_stick.popleft()
        data = a * b
        need_stick.append(a + b)
        ans += data
    else:
        break

print(ans)
```

<br>

### 💾 느낀점

합치는 순서를 고민했는데 알고 보니 순서가 답을 바꾸지 않는 문제였다.
비용이 "모든 쌍의 곱"으로 정리되는 걸 보고 나니 허탈하면서도 재미있었다.
