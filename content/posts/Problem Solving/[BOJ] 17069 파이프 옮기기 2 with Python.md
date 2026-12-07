---
author: ["Jxun-h"]
title: "[BOJ] 17069 파이프 옮기기 2 with Python"
date: "2026-12-07 03:10:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "DP", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/17069" target="_blank">BOJ 17069 파이프 옮기기 2</a>

<br>

### 💡 조건

1.  [17070번 파이프 옮기기 1](/posts/problem-solving/boj-17070-%ED%8C%8C%EC%9D%B4%ED%94%84-%EC%98%AE%EA%B8%B0%EA%B8%B0-1-with-python/)과 **완전히 같은 문제**인데 **N의 범위만 다르다.**

2.  파이프는 **가로·세로·대각선** 세 방향이 가능하고,  
    **오른쪽, 아래쪽, 오른쪽 아래 대각선**으로만 움직일 수 있다.

3.  대각선으로 움직일 때는 **지나는 네 칸이 모두 빈 칸**이어야 한다.

4.  **N은 3 이상 32 이하**이다. (17070번은 16 이하)

5.  **DP 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제

```py
4
0 0 0 0
0 0 0 0
0 0 0 0
0 0 0 0
```

#### 실행결과

```py
3
```

<br>

### ⌨️ 문제 풀이

1.  풀이는 17070번과 똑같다. **끝 칸의 위치와 파이프의 방향**을 상태로 두고,  
    방향별로 표를 세 장 만들어 채운다.

    ```py
    res[0][i][j] = res[0][i][j-1] + res[2][i][j-1]            # 가로
    res[1][i][j] = res[1][i-1][j] + res[2][i-1][j]            # 세로
    res[2][i][j] = res[0][i-1][j-1] + res[1][i-1][j-1] + res[2][i-1][j-1]  # 대각선
    ```

2.  **N이 32로 늘어난 것이 이 문제의 포인트**다.  
    경로의 수가 급격히 늘어나 **32비트 정수 범위를 넘어간다.**

3.  N이 32인 빈 격자판의 답은 **15자리가 넘는 수**가 된다.  
    다른 언어라면 자료형을 64비트로 바꿔야 하는 문제다.

4.  **파이썬은 정수 크기 제한이 없으므로** 17070번 코드를 그대로 써도 된다.  
    실제로 코드 한 글자도 고치지 않고 통과한다.

5.  재귀가 아니라 표를 채우는 방식이라 N이 두 배가 되어도 계산량은 네 배 정도라 부담이 없다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n = int(stdin.readline())
dp = [list(map(int, stdin.readline().split())) for _ in range(n)]
res = [[[0 for _ in range(n)] for __ in range(n)] for ___ in range(3)]
res[0][0][1] = 1

for i in range(2, n):
    if dp[0][i] == 0:
        res[0][0][i] = res[0][0][i - 1]

for i in range(1, n):
    for j in range(2, n):
        if dp[i][j] == 0 and dp[i - 1][j] == 0 and dp[i][j - 1] == 0:
            res[2][i][j] = res[0][i - 1][j - 1] + res[1][i - 1][j - 1] + res[2][i - 1][j - 1]

        if dp[i][j] == 0:
            res[0][i][j] = res[0][i][j - 1] + res[2][i][j - 1]
            res[1][i][j] = res[1][i - 1][j] + res[2][i - 1][j]

print(res[0][n-1][n-1] + res[1][n-1][n-1] + res[2][n-1][n-1])
```

<br>

### 💾 느낀점

1.  범위만 늘린 문제라 **파이썬으로는 같은 코드가 그대로 통과**한다.  
    [2748번 피보나치 수 2](/posts/problem-solving/boj-2748-%ED%94%BC%EB%B3%B4%EB%82%98%EC%B9%98-%EC%88%98-2-with-python/)와 똑같은 구도다.

2.  문제가 묻고 싶은 건 **자료형의 한계**인데 파이썬은 그걸 가려준다.  
    편하긴 하지만 왜 범위를 늘렸는지는 알고 넘어가야겠다.

3.  경우의 수를 세는 DP 는 N이 조금만 커져도 값이 폭발한다는 걸 다시 확인했다.
