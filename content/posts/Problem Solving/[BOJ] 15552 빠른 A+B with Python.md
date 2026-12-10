---
author: ["Jxun-h"]
title: "[BOJ] 15552 빠른 A+B with Python"
date: "2026-12-10 09:25:20+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/15552" target="_blank">BOJ 15552 빠른 A+B</a>

<br>

### 💡 조건

1.  첫 줄에 테스트 케이스의 개수 T가 주어진다.

2.  각 줄에 두 정수 A와 B가 주어지면 **A+B** 를 출력한다.

3.  입출력이 느리면 **시간 초과가 날 수 있다**는 점을 알려 주는 문제다.

4.  파이썬에서는 `input` 대신 `sys.stdin.readline` 을 쓰면 된다.

5.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
5
1 1
12 34
5 500
40 60
1000 1000
```

#### 실행결과 1

```py
2
46
505
100
2000
```

<br>

### ⌨️ 문제 풀이

1.  계산은 A+B 그대로이고, **입력을 빠르게 받는 것**이 이 문제의 주제다.

2.  `sys.stdin.readline` 을 변수에 담아 두고 쓰면 매번 속성을 찾지 않아 조금 더 빠르다.

    ```py
    ipt = stdin.readline
    num = int(ipt().rstrip())
    ```

3.  `readline` 은 줄 끝의 개행까지 가져오므로, 문자열로 쓸 때는 `rstrip()` 이 필요하다.
    숫자로 바꿀 때는 `int` 가 공백을 무시해 주어 없어도 된다.

4.  테스트 케이스를 하나 읽고 바로 출력해도 되므로 결과를 모아 둘 필요는 없다.

5.  출력이 아주 많아지는 문제라면 결과를 모았다가 한 번에 내보내는 쪽이 더 빠르다.

<br>

### 🖥 소스 코드

```py
from sys import stdin
ipt = stdin.readline
num = int(ipt().rstrip())

for step in range(num):
    a, b = ipt().split()
    a, b = int(a), int(b)

    print(a+b)
```

<br>

### 💾 느낀점

문제 자체는 A+B 지만, 입출력 방식이 결과를 가른다는 것을 알려 주는 자리라 기억에 남는다.
이후의 문제에서 `stdin.readline` 을 기본으로 쓰게 된 출발점이었다.
