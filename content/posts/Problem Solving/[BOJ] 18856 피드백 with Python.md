---
author: ["Jxun-h"]
title: "[BOJ] 18856 피드백 with Python"
date: "2026-12-10 10:05:20+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/18856" target="_blank">BOJ 18856 피드백</a>

<br>

### 💡 조건

1.  크기가 N인 수열 A를 만든다. (5 ≤ N ≤ 50)

2.  **증가하는 수열**이어야 하고, 각 값은 1 이상 1,000 이하다.

3.  **A<sub>2</sub> 는 2** 여야 하고, **A<sub>N</sub> 은 소수**여야 한다.

4.  첫 줄에 N, 둘째 줄에 수열을 공백으로 구분해 출력한다.

5.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
5
```

#### 실행결과 1

```py
5
1 2 3 4 997
```

<br>

### ⌨️ 문제 풀이

1.  조건을 만족하는 수열을 **아무거나 하나** 만들면 되는 문제다.

2.  두 번째 값이 2여야 하므로 앞의 두 개는 `1 2` 로 고정했다.

3.  그 뒤는 3부터 1씩 늘려 채운다. 증가 조건만 지키면 되므로 가장 단순한 모양이다.

    ```py
    arr = [1, 2]
    num = 3
    for step in range(n - 3):
        arr.append(num)
        num += 1
    ```

4.  마지막 값은 소수여야 하므로 **1,000 이하의 큰 소수인 997** 을 붙였다.
    앞의 값들이 최대 50 정도라 증가 조건도 자연히 지켜진다.

5.  답이 여러 가지인 문제라 아래 「실행결과」 가 예제와 다르지만 조건은 모두 만족한다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n = int(stdin.readline().rstrip())
arr = [1, 2]
num = 3
for step in range(n - 3):
    arr.append(num)
    num += 1

arr.append(997)

print(n)
print(' '.join(map(str, arr)))
```

<br>

### 💾 느낀점

조건을 만족하는 예를 직접 만드는 문제는, 가장 단순한 모양을 먼저 떠올리는 것이 빠르다.
마지막 값만 소수로 고정해 두면 나머지는 1씩 늘리는 것으로 충분했다.
