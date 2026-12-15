---
author: ["Jxun-h"]
title: "[BOJ] 1874 스택 수열 with Python"
date: "2026-12-15 21:31:35+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "스택", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/1874" target="_blank">BOJ 1874 스택 수열</a>

<br>

### 💡 조건

1.  1부터 n까지의 수를 **오름차순으로 push** 하고 임의로 pop 해 수열을 만든다.

2.  주어진 수열을 만들 수 있는지 판정하고, 가능하면 **push와 pop 순서**를 출력한다.

3.  불가능하면 `NO` 를 출력한다.

4.  **스택 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
8
4
3
6
8
7
5
2
1
```

#### 실행결과 1

```py
+
+
+
+
-
-
+
+
-
+
+
-
-
-
-
-
```

#### 예제 2

```py
5
1
2
5
3
4
```

#### 실행결과 2

```py
NO
```

<br>

### ⌨️ 문제 풀이

1.  수열을 앞에서부터 보며, **그 수가 나올 때까지 push** 한다.

    ```py
    while cnt < n:
        cnt += 1
        stack.append(cnt)
        res.append("+")
    ```

2.  그다음 스택의 꼭대기가 그 수면 pop 한다.

3.  꼭대기가 다른 수면 **그 수는 이미 스택 아래에 깔려 있다**는 뜻이라 꺼낼 수 없다.
    그때는 불가능하므로 멈춘다.

4.  push는 오름차순으로만 하므로, 한 번 지나간 수는 다시 넣을 수 없다.

5.  가능하면 기록해 둔 `+`와 `-`를 차례로 출력한다.

6.  각 수가 한 번씩 push·pop 되므로 전체가 한 번 훑는 것으로 끝난다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

res, stack = [], []
cnt, x = 0, 1

for _ in range(int(stdin.readline())):
    n = int(stdin.readline())

    while cnt < n:
         cnt += 1
         stack.append(cnt)
         res.append("+")

    top = stack[-1]
    if stack[-1] == n:
        stack.pop()
        res.append("-")
    else:
        x = 0
        break

if not x:
    print("NO")
else:
    for i in res:
        print(i)
```

<br>

### 💾 느낀점

스택의 성질을 그대로 묻는 문제라, "꼭대기가 아니면 영영 못 꺼낸다"는 점만 알면 풀린다.
연산 과정을 기록해 두었다가 마지막에 출력하는 구조도 간단해서 정리하기 좋았다.
