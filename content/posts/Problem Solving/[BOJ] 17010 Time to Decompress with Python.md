---
author: ["Jxun-h"]
title: "[BOJ] 17010 Time to Decompress with Python"
date: "2026-12-10 09:52:10+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "문자열", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/17010" target="_blank">BOJ 17010 Time to Decompress</a>

<br>

### 💡 조건

1.  첫 줄에 메시지의 줄 수 L이 주어진다.

2.  다음 L개의 줄에는 **80 미만의 양의 정수 N**과 공백, 그리고 **문자 하나**가 주어진다.

3.  각 줄마다 그 문자를 **N번 이어 붙여** 출력한다.

4.  **구현, 문자열 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
4
9 +
3 -
12 A
2 X
```

#### 실행결과 1

```py
+++++++++
---
AAAAAAAAAAAA
XX
```

<br>

### ⌨️ 문제 풀이

1.  문자열에 정수를 곱하면 그만큼 반복된 문자열이 되므로 한 줄로 끝난다.

    ```py
    n, s = stdin.readline().split()
    print(s * int(n))
    ```

2.  `split()` 이 공백을 기준으로 수와 문자를 나눠 주고, 문자 쪽은 그대로 문자열로 둔다.

3.  수만 `int` 로 바꾸면 되므로 두 값을 각각 다루었다.

4.  반복문으로 한 글자씩 찍어도 되지만, 문자열 곱셈이 훨씬 짧다.

<br>

### 🖥 소스 코드

```py
from sys import stdin
for _ in range(int(stdin.readline())):
    n, s = stdin.readline().split()
    print(s * int(n))
```

<br>

### 💾 느낀점

문자열 곱셈 하나를 아는지 묻는 문제였다.
입력에서 수와 문자를 나눠 받는 부분이 오히려 더 신경 쓰이는 자리였다.
