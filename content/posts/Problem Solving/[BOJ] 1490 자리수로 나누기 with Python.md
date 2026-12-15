---
author: ["Jxun-h"]
title: "[BOJ] 1490 자리수로 나누기 with Python"
date: "2026-12-15 19:31:05+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/1490" target="_blank">BOJ 1490 자리수로 나누기</a>

<br>

### 💡 조건

1.  **N으로 시작**하면서, **N의 0이 아닌 모든 자릿수로 나누어떨어지는** 수 중 가장 작은 것을 구한다.

2.  N은 10억 이하다.

3.  **수학 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
13
```

#### 실행결과 1

```py
132
```

#### 예제 2

```py
648
```

#### 실행결과 2

```py
648
```

#### 예제 3

```py
566
```

#### 실행결과 3

```py
56610
```

#### 예제 4

```py
1000000000
```

#### 실행결과 4

```py
1000000000
```

<br>

### ⌨️ 문제 풀이

1.  모든 자릿수로 나누어떨어져야 하므로, 그 자릿수들의 **최소공배수**로 나누어떨어지면 된다.

    ```py
    s[0] = math.lcm(s[0],s[i])
    ```

2.  0은 나눌 수 없으므로 제외하고, 중복된 자리는 한 번만 보면 된다.

3.  N 자체가 그 값으로 나누어떨어지면 N이 답이다.

4.  아니면 **N 뒤에 숫자를 붙여** 가며 가장 작은 수를 찾는다.
    한 자리를 붙여 보고(0~9), 없으면 두 자리를 붙여 보는 식이다.

    ```py
    if int(str(n) + "0"*(cnt-len(str(i))) + str(i)) % k == 0:
    ```

5.  자릿수의 최소공배수는 아무리 커도 2520(1~9의 최소공배수)이므로,
    **네 자리만 붙이면 반드시 답이 나온다.** 반복이 길어질 걱정은 없다.

6.  붙이는 수를 작은 것부터 보기 때문에 처음 찾은 것이 가장 작은 답이다.

<br>

### 🖥 소스 코드

```py
import math
n = int(input())
leng = len(str(n))
s = []
for i in str(n):
    if i != "0":
        s.append(int(i))
s = list(set(s))
for i in range(1,len(s)):
    s[0] = math.lcm(s[0],s[i])
k = s[0]
if n%k == 0:
    print(n)
else:
    cnt = 1
    check = 0
    while True:
        for i in range(0,10**cnt):
            if int(str(n) + "0"*(cnt-len(str(i))) + str(i)) % k == 0:
                print(int(str(n) + "0"*(cnt-len(str(i))) + str(i)))
                check = 1
                break
        if check == 1:
            break
        cnt += 1
```

<br>

### 💾 느낀점

"모든 자릿수로 나누어떨어진다"를 최소공배수 하나로 바꾸는 것이 첫 단계였다.
뒤에 붙일 자릿수가 많아야 네 자리라는 상한을 계산해 두면 완전 탐색을 마음 놓고 쓸 수 있다.
