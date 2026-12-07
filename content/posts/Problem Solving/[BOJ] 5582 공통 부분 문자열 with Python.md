---
author: ["Jxun-h"]
title: "[BOJ] 5582 공통 부분 문자열 with Python"
date: "2026-12-07 10:30:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "DP", "문자열", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/5582" target="_blank">BOJ 5582 공통 부분 문자열</a>

<br>

### 💡 조건

1.  두 문자열이 주어졌을 때 **두 문자열에 모두 포함된 가장 긴 공통 부분 문자열**을 찾는 문제.

2.  부분 문자열 t 란 **s 에 t 가 연속으로 나타나는 것**을 말한다.  
    즉 중간에 건너뛸 수 없다.

3.  ABRACADABRA 와 ECADADABRBCRDARA 의 가장 긴 공통 부분 문자열은 ADABR 이고 길이는 5이다.

4.  문자열은 대문자로 구성되어 있으며 길이는 1 이상 4000 이하이다.

5.  **DP, 문자열 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
ABRACADABRA
ECADADABRBCRDARA
```

#### 실행결과 1

```py
5
```

#### 예제 2

```py
UPWJCIRUCAXIIRGL
SBQNYBSBZDFNEV
```

#### 실행결과 2

```py
0
```

<br>

### ⌨️ 문제 풀이

1.  **연속**이어야 한다는 점이 LCS(최장 공통 부분 수열)와 다른 점이다.  
    중간에 건너뛸 수 없으므로 **한 글자라도 어긋나면 거기서 끊긴다.**

2.  `dp[i][j]` 를 **두 번째 문자열의 i번째 글자와 첫 번째 문자열의 j번째 글자에서 끝나는 공통 부분 문자열의 길이**로 둔다.

3.  두 글자가 같으면 **왼쪽 위 대각선 값에 1을 더한다.** 바로 앞까지 이어지던 길이에 한 글자를 붙이는 것이다.

    ```py
    if str2[i-1] == str1[j-1]:
        dp[i][j] = dp[i-1][j-1] + 1
    ```

4.  두 글자가 다르면 **0으로 둔다.** LCS 와 달리 이어지지 않으므로 거기서 끊어야 한다.  
    배열을 0으로 초기화해 두었기 때문에 따로 넣어줄 필요가 없다.

5.  답은 `dp[-1][-1]` 이 아니라 **표 전체에서 가장 큰 값**이다.  
    가장 긴 공통 부분 문자열이 문자열 끝에서 끝난다는 보장이 없기 때문이다.  
    그래서 값을 채울 때마다 바로 최댓값을 갱신했다.

6.  인덱스를 1부터 쓰려고 표를 한 칸씩 크게 잡았다. `dp[i-1][j-1]` 이 0일 때도 범위를 벗어나지 않는다.

7.  길이가 각각 4000 이라 표의 칸 수는 1,600만 개 정도가 된다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

str1 = stdin.readline().rstrip()
str2 = stdin.readline().rstrip()
length1 = len(str1)
length2 = len(str2)

dp = [[0] * (length1 + 1) for _ in range(length2 + 1)]
answer = 0

for i in range(1, length2 + 1):
    for j in range(1, length1 + 1):
        if str2[i - 1] == str1[j - 1]:
            dp[i][j] = dp[i - 1][j - 1] + 1
            answer = max(answer, dp[i][j])

print(answer)
```

<br>

### 💾 느낀점

1.  LCS 와 모양이 비슷해 보여서 헷갈렸는데, **연속 조건 때문에 식이 오히려 더 단순**했다.  
    다르면 그냥 0으로 끊으면 된다.

2.  답을 표의 마지막 칸에서 찾으면 틀린다.  
    **끝나는 위치가 어디든 될 수 있으므로** 채우면서 최댓값을 들고 다녀야 한다.

3.  인덱스를 1부터 쓰려고 표를 한 칸 크게 잡는 방식은 문자열 DP 에서 거의 항상 쓰게 되는 것 같다.  
    경계 조건을 코드가 아니라 배열 모양으로 막는 것이 편하다.
