---
author: ["Jxun-h"]
title: "[BOJ] 17298 오큰수 with Python"
date: "2026-12-15 22:30:35+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "스택", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/17298" target="_blank">BOJ 17298 오큰수</a>

<br>

### 💡 조건

1.  수열의 각 원소에 대해 **오큰수**를 구한다.

2.  오큰수는 **오른쪽에 있으면서 자기보다 큰 수 중 가장 왼쪽** 값이다.

3.  없으면 **-1** 이다. N은 1,000,000 이하다.

4.  **스택 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
4
3 5 2 7
```

#### 실행결과 1

```py
5 7 7 -1
```

#### 예제 2

```py
4
9 5 4 8
```

#### 실행결과 2

```py
-1 8 8 -1
```

<br>

### ⌨️ 문제 풀이

1.  **스택에 인덱스를 쌓아 두고**, 새 값이 스택 꼭대기의 값보다 크면 꺼내며 답을 채운다.

    ```py
    while stack and data[stack[-1]] < data[i]:
        answer[stack.pop()] = data[i]
    stack.append(i)
    ```

2.  꺼내지는 순간의 값이 **그 자리의 오큰수**다. 오른쪽에서 처음 만난 더 큰 수이기 때문이다.

3.  끝까지 꺼내지지 않은 자리는 오큰수가 없으므로 **-1** 로 남는다.
    배열을 -1로 초기화해 두면 따로 처리할 것이 없다.

4.  각 원소가 한 번씩 들어갔다 나오므로 한 번 훑는 것으로 끝난다.

5.  모든 쌍을 확인하면 제곱이라 100만에서는 불가능하다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n = int(stdin.readline())
data = list(map(int, stdin.readline().split()))
answer = [-1] * n
stack = [0]

for i in range(n):
    while stack and data[stack[-1]] < data[i]:
        answer[stack.pop()] = data[i]
    stack.append(i)

print(*answer)
```

<br>

### 💾 느낀점

"다음에 오는 더 큰 수"를 찾는 문제는 스택으로 한 번에 끝난다는 틀을 확인하는 문제였다.
답을 -1로 초기화해 두면 남은 자리를 따로 처리하지 않아도 된다는 점이 깔끔했다.
