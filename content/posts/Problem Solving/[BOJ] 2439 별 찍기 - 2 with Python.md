---
author: ["Jxun-h"]
title: "[BOJ] 2439 별 찍기 - 2 with Python"
date: "2026-12-15 17:35:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/2439" target="_blank">BOJ 2439 별 찍기 - 2</a>

<br>

### 💡 조건

1.  첫째 줄에 별 1개, 둘째 줄에 별 2개, N번째 줄에 별 N개를 찍는다.

2.  단, 별을 **오른쪽 기준으로 정렬**해야 한다.

3.  N은 1 이상 100 이하이다.

4.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
5
```

#### 실행결과 1

```py
    *
   **
  ***
 ****
*****
```

<br>

### ⌨️ 문제 풀이

1.  별 찍기 1번과 모양은 같고 **왼쪽에 공백이 붙는** 것만 다르다.

2.  i번째 줄의 별이 i개이고 전체 너비가 N칸이므로, 앞에 붙는 공백은 **N - i개**다.

    ```py
    space = ' ' * (n - i)
    print(space + ('*' * i))
    ```

3.  공백을 변수에 따로 담아 두면 줄을 만들 때 한눈에 들어온다.

4.  마지막 줄은 공백이 0개가 되어 별만 N개 남는다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n = int(stdin.readline())
for i in range(1, n + 1):
    space = ' ' * (n - i)
    print(space + ('*' * i))
```

<br>

### 💾 느낀점

공백도 결국 찍어야 하는 문자라는 걸 알고 나니 오른쪽 정렬이 어렵지 않았다.
줄마다 공백 수와 별 수의 합이 항상 N이라는 규칙 하나로 끝나는 문제였다.
