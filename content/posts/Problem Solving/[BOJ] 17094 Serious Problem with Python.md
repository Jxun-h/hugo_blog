---
author: ["Jxun-h"]
title: "[BOJ] 17094 Serious Problem with Python"
date: "2026-12-09 10:38:25+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "문자열", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/17094" target="_blank">BOJ 17094 Serious Problem</a>

<br>

### 💡 조건

1.  문자열 s는 **`2` 와 `e` 로만** 이루어져 있다.

2.  `2` 가 더 많으면 `2`, `e` 가 더 많으면 `e` 를 출력한다.

3.  개수가 같으면 `yee` 를 출력한다.

4.  s의 길이는 1 이상 10의 5제곱 이하다.

5.  **문자열 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
12
222eee222eee
```

#### 실행결과 1

```py
yee
```

#### 예제 2

```py
3
22e
```

#### 실행결과 2

```py
2
```

#### 예제 3

```py
3
e2e
```

#### 실행결과 3

```py
e
```

<br>

### ⌨️ 문제 풀이

1.  두 글자밖에 없으므로 **한쪽만 세면 나머지는 빼서 구할 수 있다.**

    ```py
    l = stdin.readline().rstrip().count('e')
    ```

2.  첫 줄에 주어진 길이 `n` 에서 `e` 의 개수를 빼면 그것이 `2` 의 개수다.

3.  두 값을 비교해 더 큰 쪽을 출력하고, 같으면 `yee` 를 출력한다.

    ```py
    if (n-l) > l:
        print(2)
    ```

4.  `count` 를 두 번 부르지 않아도 되므로 문자열을 한 번만 훑는다.

5.  길이가 10만이라 `count` 한 번이면 충분히 빠르다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n = int(stdin.readline())
l = stdin.readline().rstrip().count('e')
if (n-l) > l:
    print(2)
elif (n-l) < l:
    print('e')
else:
    print('yee')
```

<br>

### 💾 느낀점

글자가 두 종류뿐이라는 조건을 쓰면 세는 일이 절반으로 줄어든다.
주어진 길이를 그냥 버리지 않고 계산에 쓰는 것도 같은 맥락이었다.
