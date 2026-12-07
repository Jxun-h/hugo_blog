---
author: ["Jxun-h"]
title: "[BOJ] 15489 파스칼 삼각형 with Python"
date: "2026-12-07 04:30:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "DP", "수학", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/15489" target="_blank">BOJ 15489 파스칼 삼각형</a>

<br>

### 💡 조건

1.  파스칼 삼각형은 **양 끝을 제외한 각 수가 자신의 바로 왼쪽 위와 바로 오른쪽 위의 합**으로 되어 있다.

2.  **R번째 줄, C번째 수를 위 꼭짓점**으로 하고, **한 변이 포함하는 수의 개수가 W인 정삼각형**과  
    그 내부에 있는 수들의 **합**을 구하는 문제.

3.  예를 들어 3번째 줄 1번째 수를 꼭짓점으로 하고 W가 4이면  
    `1 + (1+3) + (1+4+6) + (1+5+10+10) = 42` 가 된다.

4.  2 ≤ R+W ≤ 30, 2 ≤ C+W ≤ 30, 1 ≤ W ≤ 29, C ≤ R 이다.

5.  **DP, 수학 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제

```py
3 1 4
```

#### 실행결과

```py
42
```

<br>

### ⌨️ 문제 풀이

1.  먼저 **파스칼 삼각형을 미리 만들어둔다.**  
    각 줄은 양 끝이 1이고, 가운데는 윗줄의 이웃한 두 수를 더한 값이다.

    ```py
    res = arr[-1][i] + arr[-1][i+1]
    ```

2.  R+W 와 C+W 가 30 이하이므로 **32줄 정도까지만 만들어두면** 충분하다.

3.  꼭짓점에서 아래로 내려갈수록 **삼각형의 가로 폭이 한 칸씩 넓어진다.**  
    R번째 줄에서는 C 하나, 그 다음 줄에서는 두 개, 그 다음은 세 개 하는 식이다.

4.  그래서 **줄은 R부터 R+W-1 까지**, 각 줄에서 **열은 C부터 시작해 끝을 한 칸씩 늘려가며** 더한다.

    ```py
    temp = c
    for i in range(r-1, r+w-1):
        for j in range(c-1, temp):
            ans += arr[i][j]
        temp += 1
    ```

5.  입력은 1부터 세는 번호이고 배열은 0부터이므로 **각각 1씩 빼서** 접근한다.

6.  예제의 경우 3번째 줄 1번째 수부터 네 줄을 보면서  
    1개, 2개, 3개, 4개씩 더해 42가 나온다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

arr = [[1], [1, 1], [1, 2, 1]]
r, c, w = map(int, stdin.readline().split())

for i in range(4, 32):
    temp = [1]
    length = len(arr[-1])
    for i in range(length):
        if i == length - 1:
            temp.append(1)
        else:
            res = arr[-1][i] + arr[-1][i + 1]
            temp.append(res)
    arr.append(temp)

ans = 0
temp = c
for i in range(r - 1, r + w - 1):
    for j in range(c - 1, temp):
        k = arr[i][j]
        ans += k
    temp += 1

print(ans)
```

<br>

### 💾 느낀점

1.  삼각형이 **한 줄 내려갈 때마다 폭이 하나씩 넓어진다**는 걸 변수 하나로 처리한 게 핵심이었다.  
    끝 열을 들고 다니면서 매번 1씩 늘리면 된다.

2.  파스칼 삼각형 자체는 [1010번 다리 놓기](/posts/problem-solving/boj-1010-%EB%8B%A4%EB%A6%AC-%EB%86%93%EA%B8%B0-with-python/)에서 만들어 본 것이라 어렵지 않았다.  
    한 번 만들어두면 여러 문제에서 그대로 쓸 수 있다.

3.  1부터 세는 번호와 0부터 세는 인덱스가 섞여서 헷갈리기 쉬웠다.  
    **입력을 받자마자 빼는 게 나았을 것 같다**는 생각이 들었다.
