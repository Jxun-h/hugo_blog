---
author: ["Jxun-h"]
title: "[BOJ] 1065 한수 with Python"
date: "2026-12-15 19:05:15+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/1065" target="_blank">BOJ 1065 한수</a>

<br>

### 💡 조건

1.  각 자리가 **등차수열**을 이루는 수를 **한수**라고 한다.

2.  1 이상 N 이하의 한수의 개수를 출력한다.

3.  N은 1,000 이하다.

4.  **수학 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
110
```

#### 실행결과 1

```py
99
```

#### 예제 2

```py
1
```

#### 실행결과 2

```py
1
```

#### 예제 3

```py
210
```

#### 실행결과 3

```py
105
```

#### 예제 4

```py
1000
```

#### 실행결과 4

```py
144
```

<br>

### ⌨️ 문제 풀이

1.  **한 자리 수와 두 자리 수는 모두 한수**다.
    자리가 하나뿐이거나 두 개면 차이가 하나밖에 없어 항상 등차수열이다.

2.  세 자리 수만 확인하면 된다. 각 자리를 떼어 **앞뒤 차이가 같은지** 본다.

    ```py
    x = int(num_str[0])-int(num_str[1])
    y = int(num_str[1])-int(num_str[2])
    if x == y:
        cnt+=1
    ```

3.  자리를 떼는 데는 문자열로 바꾼 뒤 인덱스로 접근했다.
    10으로 나눠 가며 꺼내도 된다.

4.  N이 1,000 이하이므로 1,000은 네 자리지만 한수가 아니고,
    위 코드에서는 `else` 로 들어가 자리 비교에서 걸러진다.

5.  N이 작아 1부터 전부 확인해도 금방 끝난다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

def solve():
    ipt = stdin.readline
    num = int(ipt().rstrip())
    cnt = 0
    for step in range(1, num+1):
        if len(str(step)) == 1:
            cnt+=1

        elif len(str(step)) == 2:
            cnt+=1

        else:
            num_str = list(str(step))
            x = int(num_str[0])-int(num_str[1])
            y = int(num_str[1])-int(num_str[2])

            if x == y:
                cnt+=1

    return cnt


print(solve())
```

<br>

### 💾 느낀점

두 자리 이하가 전부 한수라는 점만 먼저 정리하면 남는 일이 세 자리 확인뿐이었다.
자릿수를 문자열로 다루는 방식은 길이를 재기도 쉬워서 이런 문제에 잘 맞는다.
