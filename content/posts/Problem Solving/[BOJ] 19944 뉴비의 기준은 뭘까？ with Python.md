---
author: ["Jxun-h"]
title: "[BOJ] 19944 뉴비의 기준은 뭘까？ with Python"
date: "2026-12-10 10:10:10+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/19944" target="_blank">BOJ 19944 뉴비의 기준은 뭘까?</a>

<br>

### 💡 조건

1.  N과 M이 주어진다.

2.  **1학년 또는 2학년**이면 `NEWBIE!` 다.

3.  **N학년 이하이면서 뉴비가 아니면** `OLDBIE!` 다.

4.  둘 다 아니면 `TLE!` 다.

5.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
3 1
```

#### 실행결과 1

```py
NEWBIE!
```

#### 예제 2

```py
3 5
```

#### 실행결과 2

```py
TLE!
```

#### 예제 3

```py
3 3
```

#### 실행결과 3

```py
OLDBIE!
```

<br>

### ⌨️ 문제 풀이

1.  조건을 **문제에 적힌 순서 그대로** 옮기면 된다.

2.  먼저 1학년이나 2학년인지 본다. 이 조건이 가장 우선이다.

    ```py
    if m == 1 or m == 2:
        print('NEWBIE!')
    ```

3.  그다음은 N 이하이면서 2보다 큰 경우다. 앞에서 1·2학년을 걸러 냈으므로 `m > 2` 만 더하면 된다.

    ```py
    elif n >= m > 2:
        print('OLDBIE!')
    ```

4.  나머지는 모두 `TLE!` 다.

5.  연쇄 비교로 두 조건을 한 번에 적으면 "N 이하이면서 뉴비가 아니다" 가 그대로 읽힌다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n, m = map(int, stdin.readline().split())

if m == 1 or m == 2:
    print('NEWBIE!')

elif n >= m > 2:
    print('OLDBIE!')

else:
    print('TLE!')
```

<br>

### 💾 느낀점

정의를 그대로 조건문으로 옮기면 되는 문제라, 순서만 지키면 끝났다.
앞 조건에서 걸러진 값은 다시 확인하지 않아도 된다는 점을 이용하면 식이 짧아진다.
