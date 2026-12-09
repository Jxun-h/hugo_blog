---
author: ["Jxun-h"]
title: "[BOJ] 20437 문자열 게임 2 with Python"
date: "2026-12-09 10:42:25+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "문자열", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/20437" target="_blank">BOJ 20437 문자열 게임 2</a>

<br>

### 💡 조건

1.  소문자 문자열 W와 양의 정수 K가 주어진다.

2.  **어떤 문자를 정확히 K개 포함하는 가장 짧은** 연속 문자열의 길이를 구한다.

3.  또, 그런 연속 문자열 중 **첫 글자와 마지막 글자가 그 문자인 가장 긴** 것의 길이를 구한다.

4.  두 값을 공백으로 구분해 출력하고, 없으면 -1을 출력한다.

5.  1 ≤ K ≤ |W| ≤ 10,000 이고 게임은 T회 진행된다.

6.  **문자열 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
2
superaquatornado
2
abcdefghijklmnopqrstuvwxyz
5
```

#### 실행결과 1

```py
4 8
-1
```

#### 예제 2

```py
1
abaaaba
3
```

#### 실행결과 2

```py
3 4
```

<br>

### ⌨️ 문제 풀이

1.  어떤 문자를 **정확히 K개** 포함하는 가장 짧은 구간은,
    그 문자가 나온 위치들만 보면 바로 구해진다.

2.  그래서 알파벳마다 **등장 위치 목록**과 **등장 횟수**를 먼저 모아 둔다.

    ```py
    alphabet_idx[i].append(cnt)
    alphabet_cnt[i] += 1
    ```

3.  등장 횟수가 K보다 적은 글자는 애초에 답이 될 수 없으므로 후보에서 뺀다.
    후보가 하나도 남지 않으면 -1 을 출력한다.

4.  남은 글자마다 위치 목록을 **K개씩 묶어** 길이를 잰다.
    `j` 번째부터 `j+K-1` 번째까지가 한 묶음이고, 길이는 두 위치의 차에 1을 더한 값이다.

    ```py
    temp = alphabet_idx[i][j + k - 1] - alphabet_idx[i][j] + 1
    ```

5.  이 구간은 **양 끝이 모두 그 글자**이므로, 짧은 쪽 조건과 긴 쪽 조건을 같은 묶음에서 함께 잴 수 있다.
    코드에 양 끝 글자를 비교하는 조건이 남아 있지만, 같은 글자의 위치만 모았기 때문에 항상 참이다.

6.  모든 글자·모든 묶음을 돌며 최솟값과 최댓값을 갱신해 출력한다.

7.  위치 목록을 미리 만들어 두었기 때문에 구간을 하나씩 잘라 세어 볼 필요가 없다.

<br>

### 🖥 소스 코드

```py
import sys

input = sys.stdin.readline

t = int(input())

for test_case in range(t):
    alphabet_cnt = {chr(97 + x): 0 for x in range(26)}

    alphabet_idx = {chr(97 + x): [] for x in range(26)}

    str_arr = input()
    k = int(input())

    min_length = 1e12
    max_length = -1
    cnt = 0

    for i in str_arr[:-1]:
        alphabet_idx[i].append(cnt)
        alphabet_cnt[i] += 1
        cnt += 1

    alphabet_candidate = [chr(97 + x) for x in range(26)]

    for key, val in alphabet_cnt.items():

        if val < k:
            alphabet_candidate.remove(key)

    if len(alphabet_candidate) == 0:
        print(-1)
    else:
        for i in alphabet_candidate:
            temp = 0
            for j in range(0, len(alphabet_idx[i]) - k + 1):
                temp = alphabet_idx[i][j + k - 1] - alphabet_idx[i][j] + 1
                if temp > max_length and str_arr[alphabet_idx[i][j + k - 1]] == str_arr[alphabet_idx[i][j]]:
                    max_length = temp

                if temp < min_length:
                    min_length = temp

        print(min_length, max_length)
```

<br>

### 💾 느낀점

문자열을 직접 훑는 대신 **등장 위치만 모아 두면** 구간 길이가 뺄셈 한 번으로 나온다는 점이 핵심이었다.
짧은 구간과 긴 구간을 묻는 두 질문이 결국 같은 묶음에서 나온다는 것도, 위치 목록으로 바꿔 보고 나서야 보였다.
