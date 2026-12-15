---
author: ["Jxun-h"]
title: "[BOJ] 2015 수들의 합 4 with Python"
date: "2026-12-15 21:45:10+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "누적 합", "해시", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/2015" target="_blank">BOJ 2015 수들의 합 4</a>

<br>

### 💡 조건

1.  배열의 **부분합이 K인 구간의 개수**를 구한다.

2.  N은 200,000 이하이고, 수에 **음수도 포함**될 수 있다.

3.  **누적 합, 해시 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
4 0
2 -2 2 -2
```

#### 실행결과 1

```py
4
```

#### 예제 2

```py
6 5
1 2 3 4 5 0
```

#### 실행결과 2

```py
3
```

<br>

### ⌨️ 문제 풀이

1.  구간 [i, j]의 합은 **누적 합의 차이**다.
    `prefix[j] - prefix[i-1] == K` 인 쌍을 세면 된다.

2.  모든 쌍을 보면 제곱이 되므로, **앞에서부터 훑으며 세는** 방식으로 바꾼다.

3.  현재 위치의 누적 합이 S일 때, 앞에서 나온 **S - K** 의 개수가 곧 구간의 개수다.
    그 개수를 딕셔너리에 세어 두었다.

    ```py
    ans += prefix[arr[i] - k]
    prefix[arr[i]] += 1
    ```

4.  시작부터의 구간(`prefix == K`)도 따로 세어 준다.

5.  음수가 있어 투 포인터는 쓸 수 없다. **누적 합의 개수를 세는** 방식이라야 한다.

6.  `defaultdict` 를 쓰면 없는 키를 0으로 보기 때문에 조건문이 필요 없다.

<br>

### 🖥 소스 코드

```py
from sys import stdin
from collections import defaultdict

n, k = map(int, stdin.readline().split())
arr = list(map(int, stdin.readline().split()))
prefix = defaultdict(int)
ans = 0

for i in range(1, n):
    arr[i] += arr[i - 1]

for i in range(n):
    if arr[i] == k:
        ans += 1
    ans += prefix[arr[i] - k]
    prefix[arr[i]] += 1

print(ans)
```

<br>

### 💾 느낀점

1806(부분합)과 비슷해 보이지만 음수가 있어 투 포인터가 통하지 않는다는 점이 결정적이었다.
"앞에서 나온 누적 합의 개수를 센다"는 틀은 같은 유형의 문제에서 계속 쓰이는 방법이다.
