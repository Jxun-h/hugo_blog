---
author: ["Jxun-h"]
title: "[BOJ] 1764 듣보잡 with Python"
date: "2026-12-09 08:38:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "정렬", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/1764" target="_blank">BOJ 1764 듣보잡</a>

<br>

### 💡 조건

1.  듣도 못한 사람 N명과 보도 못한 사람 M명의 명단이 주어진다.

2.  **양쪽 모두에 있는 사람**(듣보잡)의 수와 명단을 **사전 순으로** 출력한다.

3.  N과 M은 500,000 이하이고 이름은 소문자로만 이루어지며 길이는 20 이하이다.
    각 명단 안에는 중복이 없다.

4.  **정렬 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
3 4
ohhenrie
charlie
baesangwook
obama
baesangwook
ohhenrie
clinton
```

#### 실행결과 1

```py
2
baesangwook
ohhenrie
```

<br>

### ⌨️ 문제 풀이

1.  양쪽에 다 있는 사람을 찾는 것이므로 **교집합**이다.
    이름을 `set` 에 담으면 찾는 비용이 거의 들지 않는다.

2.  코드는 교집합을 조금 돌아서 구한다.
    한쪽에만 있는 사람(`temp1`, `temp2`)을 각각 구해 **합집합에서 빼는** 방식이다.

    ```py
    temp1 = d_set - b_set
    temp2 = b_set - d_set

    ans.update(d_set)
    ans.update(b_set)
    ans = (ans - temp1) - temp2
    ```

3.  결과를 정렬해 개수와 함께 출력한다.
    `print(len(ans), *sorted(list(ans)), sep='\n')` 한 줄로 개수와 명단을 같이 찍었다.

4.  50만 + 50만 입력도 1초 안쪽이었다. `set` 연산이 전부라 이름 길이에도 둔감하다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n, m = map(int, stdin.readline().split())
d_set, b_set = set(), set()

for _ in range(n):
    d = stdin.readline().rstrip()
    d_set.add(d)

for _ in range(m):
    b = stdin.readline().rstrip()
    b_set. add(b)

temp1 = d_set - b_set
temp2 = b_set - d_set

ans = set()
ans.update(d_set)
ans.update(b_set)
ans = (ans - temp1) - temp2

print(len(ans), *sorted(list(ans)), sep='\n')
```

<br>

### 💾 느낀점

`d_set & b_set` 한 줄로도 되는 일을 차집합 두 번으로 돌아갔는데, 결과는 같다.
집합 연산을 어떻게 조합하든 의미가 유지된다는 걸 확인한 셈이었다.
