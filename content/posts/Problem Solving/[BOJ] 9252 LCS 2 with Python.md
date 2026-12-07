---
author: ["Jxun-h"]
title: "[BOJ] 9252 LCS 2 with Python"
date: "2026-12-07 08:10:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "DP", "문자열", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/9252" target="_blank">BOJ 9252 LCS 2</a>

<br>

### 💡 조건

1.  두 수열이 주어졌을 때 **모두의 부분 수열이 되는 수열 중 가장 긴 것**을 찾는 문제.

2.  첫째 줄에 **LCS 의 길이**를, 둘째 줄에 **LCS 자체**를 출력해야 한다.

3.  LCS 가 여러 가지인 경우에는 아무거나 출력하고, **길이가 0인 경우에는 둘째 줄을 출력하지 않는다.**

4.  문자열은 알파벳 대문자로만 이루어져 있으며 최대 1000글자이다.

5.  **DP, 문자열 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제

```py
ACAYKP
CAPCAK
```

#### 실행결과

```py
4
ACAK
```

<br>

### ⌨️ 문제 풀이

1.  길이를 구하는 부분은 [9251번 LCS](/posts/problem-solving/boj-9251-lcs-with-python/)와 똑같다.  
    같으면 대각선에 1을 더하고, 다르면 위와 왼쪽 중 큰 값을 가져온다.

2.  이 문제는 **문자열 자체를 복원**해야 한다.  
    표를 다 채운 뒤 **오른쪽 아래에서 거꾸로 되짚어 올라가면** 된다.

3.  되짚을 때는 **그 값이 어디에서 왔는지**를 보면 된다.
    -   위 칸의 값이 지금 값과 같다 → 지금 글자를 안 쓰고 위에서 온 것 → 위로 간다
    -   왼쪽 칸의 값이 지금 값과 같다 → 왼쪽에서 온 것 → 왼쪽으로 간다
    -   둘 다 아니다 → **이 글자가 LCS 에 들어간 것**이므로 담고 대각선으로 간다

    ```py
    if lcs[x-1][y] == cost:   solve(x-1, y, cost)
    elif lcs[x][y-1] == cost: solve(x, y-1, cost)
    else:                     ans.append(a[x-1]); solve(x-1, y-1, lcs[x-1][y-1])
    ```

4.  길이가 0이 되면 더 담을 것이 없으므로 거기서 멈춘다.

5.  뒤에서부터 담았기 때문에 **출력할 때 뒤집어야** 올바른 순서가 된다.

6.  재귀 깊이가 최대 2000 까지 갈 수 있어서 **재귀 한도를 늘려** 두었다.

7.  길이가 0이면 둘째 줄을 출력하지 않아야 하는데, 담긴 것이 없으면 빈 문자열이 출력된다.

<br>

### 🖥 소스 코드

```py
from sys import stdin, setrecursionlimit
setrecursionlimit(10**7)

a, b = stdin.readline().rstrip(), stdin.readline().rstrip()
length_a = len(a)
length_b = len(b)
lcs = [[0] * (length_b + 1) for _ in range(length_a + 1)]
ans = []

for i in range(length_a + 1):
    for j in range(length_b + 1):
        if i == 0 or j == 0:
            lcs[i][j] = 0
        elif a[i - 1] == b[j - 1]:
            lcs[i][j] = lcs[i - 1][j - 1] + 1
        else:
            lcs[i][j] = max(lcs[i - 1][j], lcs[i][j - 1])


def solve(x, y, cost):
    if cost == 0:
        return
    if lcs[x - 1][y] == cost:
        solve(x - 1, y, cost)

    elif lcs[x][y - 1] == cost:
        solve(x, y - 1, cost)

    else:
        ans.append(a[x - 1])
        solve(x - 1, y - 1, lcs[x - 1][y - 1])


solve(length_a, length_b, lcs[length_a][length_b])
print(lcs[length_a][length_b])
if ans is not None:
    print(''.join(reversed(ans)))
```

<br>

### 💾 느낀점

1.  **표를 채우는 것과 답을 복원하는 것은 다른 일**이라는 걸 알게 된 문제였다.  
    길이만 구할 때는 어디서 왔는지 기록할 필요가 없지만, 복원하려면 되짚어야 한다.

2.  되짚을 때 따로 경로를 저장해두지 않고 **값만 비교해서 방향을 정하는 방식**이 깔끔했다.  
    표에 이미 정보가 다 들어 있어서 추가 메모리가 필요 없다.

3.  뒤에서부터 담으니 마지막에 뒤집어야 한다는 걸 깜빡하기 쉽다.  
    예제에서 글자 순서가 거꾸로 나와서 바로 알 수 있었다.
