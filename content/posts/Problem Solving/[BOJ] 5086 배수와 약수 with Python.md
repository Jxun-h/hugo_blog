---
author: ["Jxun-h"]
title: "[BOJ] 5086 배수와 약수 with Python"
date: "2026-12-15 20:43:30+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/5086" target="_blank">BOJ 5086 배수와 약수</a>

<br>

### 💡 조건

1.  두 자연수가 주어진다.

2.  첫 수가 둘째 수의 **약수면 `factor`**, **배수면 `multiple`**, 둘 다 아니면 `neither` 를 출력한다.

3.  `0 0` 이 나오면 끝난다. **두 수가 같은 경우는 없다.**

4.  **수학 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
8 16
32 4
17 5
0 0
```

#### 실행결과 1

```py
factor
multiple
neither
```

<br>

### ⌨️ 문제 풀이

1.  약수인지 배수인지는 **어느 쪽이 큰지**로 먼저 갈린다.

2.  첫 수가 작으면 약수 후보이므로 `b % a == 0` 인지 본다.

    ```py
    if a < b:
        if b % a == 0:
            print('factor')
        else:
            print('neither')
    ```

3.  첫 수가 크면 배수 후보이므로 `a % b == 0` 인지 본다.

4.  두 수가 같은 경우는 **입력에 없다고 문제에서 보장**한다.
    그래서 두 갈래만 적어도 모든 입력이 처리된다.

5.  크기를 먼저 보지 않고 양쪽 나머지를 모두 확인해도 같은 결과가 나온다.

<br>

### 🖥 소스 코드

```py
from sys import stdin


while 1:
    a, b = map(int, stdin.readline().rstrip().split())
    if a == b == 0:
        break

    else:
        if a < b:
            if b % a == 0:
                print('factor')
            else:
                print('neither')
                
        elif a > b:
            if a % b == 0:
                print('multiple')
            else:
                print('neither')
```

<br>

### 💾 느낀점

약수와 배수의 관계를 크기 비교로 먼저 가르면 조건이 깔끔하게 둘로 나뉜다.
"두 수가 같은 경우는 없다"는 한 줄이 분기를 하나 줄여 주는데, 조건을 읽지 않으면 불안해지는 부분이다.
