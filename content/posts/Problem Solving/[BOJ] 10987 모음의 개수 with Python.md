---
author: ["Jxun-h"]
title: "[BOJ] 10987 모음의 개수 with Python"
date: "2026-12-09 10:30:05+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "문자열", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/10987" target="_blank">BOJ 10987 모음의 개수</a>

<br>

### 💡 조건

1.  알파벳 소문자로만 이루어진 단어가 주어진다.

2.  **모음(a, e, i, o, u)의 개수**를 출력한다.

3.  단어의 길이는 1 이상 100 이하다.

4.  **문자열 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
baekjoon
```

#### 실행결과 1

```py
4
```

<br>

### ⌨️ 문제 풀이

1.  글자를 하나씩 보며 모음인지 확인해도 되지만,
    모음이 다섯 개뿐이므로 **모음마다 `count` 를 한 번씩** 부르는 쪽이 더 짧다.

2.  모음을 리스트로 두고 돌면서 세어 더한다.

    ```py
    for i in ['a', 'e', 'i', 'o', 'u']:
        ans += s.count(i)
    ```

3.  `count` 는 겹치지 않게 세므로 한 글자를 셀 때는 그냥 등장 횟수가 된다.

4.  단어가 소문자로만 이루어져 있어 대소문자를 맞출 필요가 없다.

5.  길이가 100 이하라 다섯 번을 훑어도 부담이 없다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

s = stdin.readline().rstrip()
ans = 0
for i in ['a', 'e', 'i', 'o', 'u']:
    ans += s.count(i)

print(ans)
```

<br>

### 💾 느낀점

반복문 하나로 모든 글자를 보는 대신, 찾을 대상이 적을 때는 대상 쪽을 도는 게 더 짧아진다.
비교 조건을 `in` 으로 적지 않아도 돼서 코드가 담백해졌다.
