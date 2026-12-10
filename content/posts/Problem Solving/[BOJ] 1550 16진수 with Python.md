---
author: ["Jxun-h"]
title: "[BOJ] 1550 16진수 with Python"
date: "2026-12-10 09:25:15+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "수학", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/1550" target="_blank">BOJ 1550 16진수</a>

<br>

### 💡 조건

1.  16진수 수가 주어진다. 길이는 최대 6글자이고 0~9와 A~F로 이루어진다.

2.  이 수를 **10진수로 변환해** 출력한다.

3.  입력은 음이 아닌 정수다.

4.  **구현, 수학 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
A
```

#### 실행결과 1

```py
10
```

<br>

### ⌨️ 문제 풀이

1.  `int` 에 진법을 함께 넘기면 변환이 한 번에 끝난다.

    ```py
    print(int(stdin.readline().rstrip(), 16))
    ```

2.  `int(문자열, 16)` 은 `A`~`F` 를 10~15로 알아서 해석한다. 소문자도 함께 받아 준다.

3.  줄 끝의 개행을 떼지 않으면 변환에서 예외가 나므로 `rstrip()` 이 필요하다.

4.  자리마다 16의 거듭제곱을 곱해 더하는 방식으로도 되지만, 내장 함수가 같은 일을 한다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

print(int(stdin.readline().rstrip(), 16))
```

<br>

### 💾 느낀점

진법 변환은 파이썬에서 내장 함수 하나로 끝나기 때문에, 직접 구현할지 말지만 정하면 되는 문제였다.
입력 끝의 개행을 떼는 부분이 이런 짧은 문제에서 오히려 자주 걸린다.
