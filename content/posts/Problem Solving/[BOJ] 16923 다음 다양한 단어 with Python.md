---
author: ["Jxun-h"]
title: "[BOJ] 16923 다음 다양한 단어 with Python"
date: "2026-12-09 10:38:20+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "문자열", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/16923" target="_blank">BOJ 16923 다음 다양한 단어</a>

<br>

### 💡 조건

1.  **다양한 단어**는 서로 다른 알파벳 소문자로만 이루어진 단어다.

2.  다양한 단어 S가 주어지면 **사전 순으로 바로 다음에 오는** 다양한 단어를 구한다.

3.  다음 단어가 없으면 -1을 출력한다.

4.  S의 길이는 26 이하다.

5.  **문자열 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
codeplus
```

#### 실행결과 1

```py
codeplusa
```

#### 예제 2

```py
abc
```

#### 실행결과 2

```py
abcd
```

#### 예제 3

```py
zyxwvutsrqponmlkjihgfedcba
```

#### 실행결과 3

```py
-1
```

#### 예제 4

```py
abcdefghijklmnopqrstuvwzyx
```

#### 실행결과 4

```py
abcdefghijklmnopqrstuvx
```

<br>

### ⌨️ 문제 풀이

1.  먼저 알파벳마다 **단어에서 몇 번째 자리에 있는지**를 기록해 둔다.
    없으면 0으로 남는다.

    ```py
    pos_alpha[ord(s[idx]) - 97] = idx + 1
    ```

2.  길이가 26보다 짧으면 **아직 안 쓴 글자가 남아 있다.**
    그중 가장 작은 글자를 뒤에 붙이면 바로 다음 단어가 된다.
    길이를 늘리는 것이 사전 순으로 가장 가까운 변화이기 때문이다.

    ```py
    if not pos_alpha[i]:
        s.append(chr(i + 97))
    ```

3.  길이가 26이면 더 붙일 글자가 없다.
    이때는 **뒤에서부터** 자리를 보며 그 자리를 더 큰 글자로 바꿀 수 있는지 찾는다.

4.  바꿔 넣을 글자는 **그 자리보다 뒤쪽에 있던 글자**여야 한다.
    앞쪽 글자를 가져오면 앞부분에서 중복이 생기기 때문이다.

    ```py
    if pos_alpha[ord(s[i]) - 97] < pos_alpha[j]:
        s[i] = chr(j + 97)
    ```

5.  바꾼 뒤에는 **그 자리까지만 남기고 잘라 낸다.**
    뒤를 짧게 만드는 것이 사전 순으로 가장 가까운 단어다.

    ```py
    s = s[:i+1]
    ```

6.  뒤에서부터 보기 때문에 처음 찾은 것이 곧 가장 가까운 답이다.

7.  끝까지 바꿀 자리를 못 찾으면 -1 을 출력한다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

s = list(stdin.readline().rstrip())
pos_alpha = [0 for _ in range(26)]
length = len(s)
idx = 0

while idx < length:
    pos_alpha[ord(s[idx]) - 97] = idx + 1
    idx += 1


def solve(s):
    if idx < 26:
        for i in range(26):
            if not pos_alpha[i]:
                s.append(chr(i + 97))
                print(*s, sep='')
                return
    else:
        for i in range(25, -1, -1):
            for j in range(ord(s[i]) - 97 + 1, 26):
                if pos_alpha[ord(s[i]) - 97] < pos_alpha[j]:
                    s[i] = chr(j + 97)
                    s = s[:i+1]
                    print(*s, sep='')
                    return

    print(-1)
    return


solve(s)
```

<br>

### 💾 느낀점

"다음 순열"과 비슷하지만, 길이를 늘릴 수도 있고 잘라 낼 수도 있다는 점이 달랐다.
글자가 모두 다르다는 조건 덕분에 위치를 알파벳별로 하나씩만 저장해도 충분했던 게 풀이를 많이 단순하게 만들었다.
