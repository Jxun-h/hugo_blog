---
author: ["Jxun-h"]
title: "[BOJ] 4435 중간계 전쟁 with Python"
date: "2026-12-15 18:18:25+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/4435" target="_blank">BOJ 4435 중간계 전쟁</a>

<br>

### 💡 조건

1.  간달프 군대와 사우론 군대의 종족별 인원이 주어진다.

2.  종족마다 점수가 정해져 있다. 간달프 쪽은 **1·2·3·3·4·10**, 사우론 쪽은 **1·2·2·2·3·5·10** 이다.

3.  총점을 비교해 전투마다 결과 문장을 출력한다.
    이기면 `Good triumphs over Evil`, 지면 `Evil eradicates all trace of Good`,
    비기면 `No victor on this battle field` 다.

4.  전투 번호를 붙여 `Battle N: ` 형식으로 출력한다.

5.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
3
1 1 1 1 1 1
1 1 1 1 1 1 1
0 0 0 0 0 10
0 1 1 1 1 0 0
1 0 0 0 0 0
1 0 0 0 0 0 0
```

#### 실행결과 1

```py
Battle 1: Evil eradicates all trace of Good
Battle 2: Good triumphs over Evil
Battle 3: No victor on this battle field
```

<br>

### ⌨️ 문제 풀이

1.  종족별 점수를 **리스트로 적어 두면** 입력 순서와 그대로 대응된다.

    ```py
    gan = [1, 2, 3, 3, 4, 10]
    sa = [1, 2, 2, 2, 3, 5, 10]
    ```

2.  각 종족 인원에 점수를 곱해 더하면 그 군대의 총점이다.
    두 군대의 종족 수가 달라 반복을 따로 돌렸다.

3.  총점을 비교해 세 문장 중 하나를 고른다.

4.  출력 형식에 전투 번호가 들어가므로 `format` 으로 앞부분을 먼저 만들어 두고 문장을 붙였다.

    ```py
    answer = 'Battle {}: '.format(b + 1)
    ```

5.  `zip` 과 `sum` 을 쓰면 곱해 더하는 부분을 한 줄로 줄일 수 있다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

gan = [1, 2, 3, 3, 4, 10]
sa = [1, 2, 2, 2, 3, 5, 10]

for b in range(int(stdin.readline())):
    answer = 'Battle {}: '.format(b + 1)
    temp1, temp2 = 0, 0
    g, s = list(map(int, stdin.readline().split())), list(map(int, stdin.readline().split()))
    for i in range(len(g)):
        temp1 += g[i] * gan[i]

    for i in range(len(s)):
        temp2 += s[i] * sa[i]

    if temp1 > temp2:
        answer += 'Good triumphs over Evil'
    elif temp1 < temp2:
        answer += 'Evil eradicates all trace of Good'
    else:
        answer += 'No victor on this battle field'

    print(answer)
```

<br>

### 💾 느낀점

점수표를 리스트로 옮겨 두니 입력을 받는 순서 그대로 곱해 더하면 끝났다.
출력 문장이 길어 오타가 나기 쉬운 문제라, 문장을 먼저 정확히 옮겨 적고 나머지를 채웠다.
