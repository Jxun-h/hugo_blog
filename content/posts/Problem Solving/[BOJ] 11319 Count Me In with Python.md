---
author: ["Jxun-h"]
title: "[BOJ] 11319 Count Me In with Python"
date: "2026-12-09 10:30:20+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "문자열", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/11319" target="_blank">BOJ 11319 Count Me In</a>

<br>

### 💡 조건

1.  영어 문장이 주어지면 **자음과 모음의 개수**를 출력한다.

2.  모음은 `A E I O U` 와 그 소문자다.

3.  문장은 알파벳과 공백으로만 이루어지고 1000자를 넘지 않는다.

4.  문장 수 S는 1 이상 100 이하이고, 각 줄에 자음 수와 모음 수를 공백으로 구분해 출력한다.

5.  **문자열 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
3
You can win this thing
May be too optimistic
Just try to have fun
```

#### 실행결과 1

```py
12 6
10 8
11 5
```

<br>

### ⌨️ 문제 풀이

1.  대문자와 소문자를 모두 세야 하므로 **먼저 소문자로 통일**한다.
    그러면 모음 다섯 개만 확인하면 된다.

2.  공백은 자음도 모음도 아니므로 **아예 지워 둔다.**
    그래야 나중에 길이에서 빼는 계산이 맞는다.

    ```py
    s = stdin.readline().rstrip().lower().replace(" ", '')
    ```

3.  모음은 `count` 로 다섯 번 세어 더한다.

4.  알파벳만 남아 있으므로 **나머지가 전부 자음**이다.
    자음을 따로 셀 필요 없이 길이에서 모음 수를 빼면 된다.

    ```py
    print(len(s) - ans1, ans1)
    ```

5.  한 줄에 두 값을 공백으로 구분해 출력하는 것은 `print` 에 두 값을 넘기면 기본 동작이다.

<br>

### 🖥 소스 코드

```py
from sys import stdin
a = ['a','e','i','o','u']

for i in range(int(stdin.readline())):
    s = stdin.readline().rstrip().lower().replace(" ", '')
    ans1 = 0
    for j in a:
        ans1 += s.count(j)

    print(len(s) - ans1, ans1)
```

<br>

### 💾 느낀점

모음만 세고 나머지는 빼는 방식이 두 번 훑는 수고를 줄여 줬다.
다만 그러려면 공백을 미리 지워 두는 전제가 필요해서, 계산보다 준비하는 쪽에 조건이 숨어 있었다.
