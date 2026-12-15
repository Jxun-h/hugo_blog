---
author: ["Jxun-h"]
title: "[BOJ] 4766 일반 화학 실험 with Python"
date: "2026-12-15 20:43:05+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/4766" target="_blank">BOJ 4766 일반 화학 실험</a>

<br>

### 💡 조건

1.  측정한 온도가 순서대로 주어진다.

2.  **1분 동안 변화한 온도**(직전 값과의 차이)를 소수점 둘째 자리까지 출력한다.

3.  **999** 가 나오면 입력이 끝난다.

4.  **수학 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
10.0
12.05
30.25
20
999
```

#### 실행결과 1

```py
2.05
18.20
-10.25
```

<br>

### ⌨️ 문제 풀이

1.  첫 값을 **직전 온도**로 들고 시작한다.

2.  새 값을 읽을 때마다 **현재 - 직전**을 출력하고, 직전 값을 갱신한다.

    ```py
    print('%.2f' % (k - n))
    n = k
    ```

3.  온도가 소수일 수 있어 `float` 으로 받았다.

4.  999는 종료 표시이므로 차이를 출력하지 않는다.

5.  적어도 두 번 측정한다는 조건이 있어 첫 값만 들어오는 경우는 없다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n = float(stdin.readline().rstrip())

while 1:
    k = float(stdin.readline().rstrip())

    if k == 999:
        break
    else:
        print('%.2f' % (k - n))
        n = k
```

<br>

### 💾 느낀점

직전 값을 변수 하나에 들고 다니면 되는 문제라, 값을 모두 저장할 필요가 없었다.
입력이 끝나는 표시를 출력에 포함하지 않도록 하는 것만 챙기면 되는 문제였다.
