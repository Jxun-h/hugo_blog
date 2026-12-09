---
author: ["Jxun-h"]
title: "[BOJ] 5525 IOIOI with Python"
date: "2026-12-09 10:14:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "문자열", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/5525" target="_blank">BOJ 5525 IOIOI</a>

<br>

### 💡 조건

1.  `P1` 은 `IOI`, `P2` 는 `IOIOI` 처럼 **I와 O가 번갈아 나오고 O가 N개**인 문자열이다.

2.  문자열 S 안에 `PN` 이 **몇 군데 들어 있는지** 구한다. 겹쳐 있어도 각각 센다.

3.  첫째 줄에 N, 둘째 줄에 S의 길이 M, 셋째 줄에 S가 주어진다.

4.  **문자열 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
1
13
OOIOIOIOIIOII
```

#### 실행결과 1

```py
4
```

#### 예제 2

```py
2
13
OOIOIOIOIIOII
```

#### 실행결과 2

```py
2
```

<br>

### ⌨️ 문제 풀이

1.  `PN` 을 매번 통째로 비교하면 길이가 길 때 너무 느리다.
    대신 **`IOI` 가 몇 번 이어졌는지**만 세어 나가면 한 번만 훑고 끝낼 수 있다.

2.  위치 `i` 를 가운데로 보고 앞뒤 세 글자를 확인한다.
    `IOI` 면 이어진 횟수 `pattern` 을 하나 늘린다.

    ```py
    if s[i-1] == 'I' and s[i] == 'O' and s[i + 1] == 'I':
        pattern += 1
    ```

3.  `pattern` 이 N이 되면 `PN` 하나를 찾은 것이다.
    겹치는 것도 세야 하므로 0으로 되돌리지 않고 **1만 줄인다.**

    ```py
    if pattern == n:
        res += 1
        pattern -= 1
    ```

4.  가운데가 `OIO` 인 자리는 `IOI` 들 사이에 끼어 있는 자리라서 끊긴 것이 아니다.
    그래서 아무 것도 하지 않고 지나간다.

5.  둘 다 아니면 사슬이 끊어진 것이므로 `pattern` 을 0으로 되돌린다.

6.  `i` 를 1부터 `M-2` 까지 돌면 앞뒤 글자가 항상 존재해 범위를 벗어나지 않는다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n = int(stdin.readline())
m = int(stdin.readline())
s = stdin.readline().rstrip()
pattern, res = 0, 0

for i in range(1, m - 1):
    if s[i-1] == 'I' and s[i] == 'O' and s[i + 1] == 'I':
        pattern += 1
        if pattern == n:
            res += 1
            pattern -= 1
    elif s[i-1] == 'O' and s[i] == 'I' and s[i + 1] == 'O':
        pass

    else:
        pattern = 0

print(res)
```

<br>

### 💾 느낀점

겹치는 경우를 세야 한다는 조건이 `pattern` 을 0이 아니라 1만 줄이는 한 줄로 해결됐다.
`OIO` 자리를 그냥 지나가게 둔 것도, 사슬이 끊기지 않았다는 의미를 그대로 코드로 옮긴 것이라 설명하기 쉬웠다.
