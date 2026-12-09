---
author: ["Jxun-h"]
title: "[BOJ] 2800 괄호 제거 with Python"
date: "2026-12-09 10:04:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "문자열", "브루트포스 알고리즘", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/2800" target="_blank">BOJ 2800 괄호 제거</a>

<br>

### 💡 조건

1.  괄호가 올바르게 쳐진 수식이 주어진다.

2.  **쌍이 되는 괄호끼리** 제거해서 나올 수 있는 **서로 다른 식**을 모두 구한다.

3.  결과는 **사전 순**으로 출력한다.

4.  수식의 길이는 최대 200이고 괄호 쌍은 1개 이상 10개 이하다.

5.  **문자열, 브루트포스 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
(0/(0))
```

#### 실행결과 1

```py
(0/0)
0/(0)
0/0
```

#### 예제 2

```py
(2+(2*2)+2)
```

#### 실행결과 2

```py
(2+2*2+2)
2+(2*2)+2
2+2*2+2
```

#### 예제 3

```py
(1+(2*(3+4)))
```

#### 실행결과 3

```py
(1+(2*3+4))
(1+2*(3+4))
(1+2*3+4)
1+(2*(3+4))
1+(2*3+4)
1+2*(3+4)
1+2*3+4
```

<br>

### ⌨️ 문제 풀이

1.  괄호 쌍이 많아야 10개다.
    각 쌍을 지울지 말지 고르는 경우가 2의 10제곱이라 **전부 만들어 봐도 된다.**

2.  먼저 어떤 여는 괄호와 어떤 닫는 괄호가 짝인지 찾는다.
    스택에 여는 괄호의 위치를 쌓고, 닫는 괄호를 만나면 가장 최근 것을 꺼내 짝지으면 된다.

    ```py
    if s[i] == '(':
        pre.append(i)
    elif s[i] == ')':
        if pre:
            start_end[pre.pop()] = i
    ```

3.  짝 목록 `g` 에서 **조합**을 뽑는다.
    1개 고르는 경우부터 전부 고르는 경우까지 돌린다.

    ```py
    for i in range(1, len(g) + 1):
        for comb in list(set(combinations(g, i))):
    ```

4.  고른 짝의 위치를 빈 문자열로 바꾸면 그 괄호만 사라진 식이 된다.
    원본을 건드리면 안 되므로 `s[:]` 로 복사해 두고 지운다.

    ```py
    temp = s[:]
    for st, end in comb:
        temp[st] = ''
        temp[end] = ''
    ```

5.  서로 다른 식만 세야 하므로 결과를 **집합** `ans` 에 모은다.
    괄호를 어떻게 지워도 같은 모양이 되는 경우가 있기 때문이다.

6.  마지막에 정렬해 한 줄씩 출력한다.
    1개 이상 지운 경우만 돌렸으므로 원래 식은 결과에 들어가지 않는다.

<br>

### 🖥 소스 코드

```py
from sys import stdin
from itertools import combinations

start_end = {}
s = list(stdin.readline().rstrip())
pre = []
for i in range(len(s)):
    if s[i] == '(':
        pre.append(i)

    elif s[i] == ')':
        if pre:
            start_end[pre.pop()] = i


g = []

for start, end in sorted(start_end.items()):
    g.append((start, end))


ans = set()

for i in range(1, len(g) + 1):
    for comb in list(set(combinations(g, i))):
        temp = s[:]
        for st, end in comb:
            temp[st] = ''
            temp[end] = ''
            ans.add(''.join(temp))

print(*sorted(ans), sep='\n')
```

<br>

### 💾 느낀점

괄호 쌍이 10개까지라는 조건을 보고 전부 만들어 보는 방향을 잡았다.
짝을 찾는 부분은 스택이 정석이고, 중복 제거는 집합에 맡기면 되니 두 단계가 깔끔하게 나뉘었다.
