---
author: ["Jxun-h"]
title: "[BOJ] 14614 Calculate! with Python"
date: "2026-12-15 19:26:25+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "비트마스킹", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/14614" target="_blank">BOJ 14614 Calculate!</a>

<br>

### 💡 조건

1.  A에 **B를 C번 XOR** 한 결과를 출력한다.

2.  12833과 같은 문제다.

3.  **수학, 비트마스킹 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
1 1 1
```

#### 실행결과 1

```py
0
```

#### 예제 2

```py
3 5 5
```

#### 실행결과 2

```py
6
```

<br>

### ⌨️ 문제 풀이

1.  같은 값으로 두 번 XOR 하면 원래대로 돌아온다.

2.  그래서 C가 **짝수면 A**, **홀수면 A XOR B** 다.

    ```py
    if c % 2 == 0:
        print(a)
    else:
        print(a ^ b)
    ```

3.  C가 아무리 커도 **홀짝만 보면** 되므로 반복할 필요가 없다.

4.  12833과 같은 내용이라 같은 코드를 그대로 냈다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

a, b, c = map(int, stdin.readline().rstrip().split())

if c % 2 == 0:
    print(a)
else:
    print(a ^ b)
```

<br>

### 💾 느낀점

같은 성질을 묻는 문제가 번호를 바꿔 다시 나온 경우라, 앞서 쓴 코드를 그대로 썼다.
XOR의 상쇄 성질은 이렇게 반복해서 나오니 외워 둘 만하다.
