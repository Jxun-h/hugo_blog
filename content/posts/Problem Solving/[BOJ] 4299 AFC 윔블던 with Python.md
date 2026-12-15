---
author: ["Jxun-h"]
title: "[BOJ] 4299 AFC 윔블던 with Python"
date: "2026-12-15 20:36:15+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/4299" target="_blank">BOJ 4299 AFC 윔블던</a>

<br>

### 💡 조건

1.  두 팀 점수의 **합과 차**가 주어진다.

2.  두 팀의 점수를 **큰 쪽부터** 출력한다.

3.  점수는 음이 아닌 정수여야 하고, 그런 경기 결과가 없으면 **-1** 을 출력한다.

4.  **수학 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
3 1
```

#### 실행결과 1

```py
2 1
```

<br>

### ⌨️ 문제 풀이

1.  합을 S, 차를 D라 하면 두 점수는 **(S+D)/2** 와 **(S-D)/2** 다.

2.  답이 되려면 두 조건이 필요하다.
    **차가 합보다 클 수 없고**, **합과 차의 홀짝이 같아야** 한다.

    ```py
    if (arr[0]-arr[1]) < 0 or (arr[0]-arr[1]) % 2 != 0:
        print(-1)
    ```

3.  홀짝이 다르면 나눈 값이 정수가 되지 않는다. 점수는 정수여야 하므로 불가능하다.

4.  조건을 통과하면 두 값을 구해 큰 쪽부터 출력한다.

5.  합과 차가 모두 0이면 0 0이 답이다. 식이 그대로 처리한다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

arr = list(map(int, stdin.readline().rstrip().split()))

if (arr[0]-arr[1]) < 0 or (arr[0]-arr[1]) % 2 != 0:
    print(-1)
else:
    result = [int((arr[0]+arr[1])/2), int((arr[0]-arr[1])/2)]
    print(max(result), min(result))
```

<br>

### 💾 느낀점

연립방정식 두 줄이면 끝나는데, 정수가 되는지와 음수가 아닌지를 확인하는 부분이 진짜 문제였다.
"합과 차의 홀짝이 같아야 한다"는 조건은 식을 쓰기 전에는 잘 떠오르지 않는다.
