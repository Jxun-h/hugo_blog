---
author: ["Jxun-h"]
title: "[BOJ] 9506 약수들의 합 with Python"
date: "2026-12-15 18:55:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "수학", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/9506" target="_blank">BOJ 9506 약수들의 합</a>

<br>

### 💡 조건

1.  **자신을 제외한 모든 약수의 합**이 자기 자신과 같으면 완전수다.

2.  n이 완전수면 `n = 1 + 2 + ...` 형태로 약수를 더하는 식을 출력하고,
    아니면 `n is NOT perfect.` 를 출력한다.

3.  입력의 마지막은 **-1** 이다. n은 2보다 크고 100,000보다 작다.

4.  **구현, 수학 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
6
12
28
-1
```

#### 실행결과 1

```py
6 = 1 + 2 + 3
12 is NOT perfect.
28 = 1 + 2 + 4 + 7 + 14
```

<br>

### ⌨️ 문제 풀이

1.  약수를 찾을 때 **짝으로 찾으면** 반복을 절반 이하로 줄일 수 있다.
    i가 약수면 `n // i` 도 약수다.

    ```py
    for i in range(2, n // 2):
        if n % i == 0 and i not in arr:
            arr.append(i)
            arr.append(n // i)
    ```

2.  1은 항상 약수이므로 처음부터 리스트에 넣어 두었다.
    자신(n)은 제외해야 하므로 넣지 않는다.

3.  찾은 약수를 **정렬**해야 출력 순서가 작은 것부터 된다.

4.  합이 n과 같으면 완전수다. 출력은 `+` 를 사이에 넣어야 해서
    **마지막 약수만 따로** 찍었다.

    ```py
    for i in range(len(arr) - 1):
        print('{} + '.format(arr[i]), end='')
    print('{}'.format(arr[-1]))
    ```

5.  `' + '.join(map(str, arr))` 를 쓰면 이 부분이 한 줄로 끝난다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

while 1:
    arr = [1]
    n = int(stdin.readline())
    if n == -1:
        break

    for i in range(2, n // 2):
        if n % i == 0 and i not in arr:
            arr.append(i)
            arr.append(n // i)

    arr.sort()
    
    if sum(arr) == n:
        print('{} = '.format(n), end='')
        for i in range(len(arr) - 1):
            print('{} + '.format(arr[i]), end='')
        print('{}'.format(arr[-1]))

    else:
        print(n, 'is NOT perfect.')
```

<br>

### 💾 느낀점

약수를 짝으로 찾는 방법은 범위가 커질수록 차이가 크게 나서 익혀 둘 만하다.
출력에서 구분자를 마지막 항목만 빼고 넣는 처리는 `join` 으로 대체할 수 있다는 걸 쓰고 나서 떠올렸다.
