---
author: ["Jxun-h"]
title: "[BOJ] 8393 합 with Python"
date: "2026-12-15 18:46:30+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/8393" target="_blank">BOJ 8393 합</a>

<br>

### 💡 조건

1.  n이 주어진다.

2.  **1부터 n까지의 합**을 출력한다.

3.  n은 1 이상 10,000 이하다.

4.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
3
```

#### 실행결과 1

```py
6
```

<br>

### ⌨️ 문제 풀이

1.  1부터 n까지를 만들어 `sum` 으로 더했다.

    ```py
    print(sum([x for x in range(1, int(...)+1)]))
    ```

2.  `sum(range(1, n+1))` 로 쓰면 리스트를 만들지 않아 더 가볍다.

3.  공식 `n(n+1)/2` 로 구하면 반복 없이 끝난다.
    n이 10,000이라 어느 쪽이든 차이는 없다.

<br>

### 🖥 소스 코드

```py
from sys import stdin
print(sum([x for x in range(1, int(stdin.readline().rstrip())+1)]))
```

<br>

### 💾 느낀점

가장 기본적인 합 구하기라 세 가지 방법이 모두 통하는 문제다.
리스트를 만들지 않고도 `sum` 에 `range` 를 바로 넘길 수 있다는 점은 기억해 둘 만하다.
