---
author: ["Jxun-h"]
title: "[BOJ] 15680 연세대학교 with Python"
date: "2026-12-10 09:25:35+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/15680" target="_blank">BOJ 15680 연세대학교</a>

<br>

### 💡 조건

1.  첫째 줄에 N이 주어진다. (N = 0 또는 1)

2.  **N = 0** 이면 연세대학교의 영문명 `YONSEI` 를 출력한다.

3.  **N = 1** 이면 슬로건 `Leading the Way to the Future` 를 출력한다.

4.  대소문자를 구별해야 한다.

5.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
0
```

#### 실행결과 1

```py
YONSEI
```

<br>

### ⌨️ 문제 풀이

1.  값이 둘 중 하나이므로 조건문 하나면 끝난다.

    ```py
    if x == 0:
        print('YONSEI')
    else:
        print('Leading the Way to the Future')
    ```

2.  영문명은 모두 대문자, 슬로건은 단어마다 첫 글자만 대문자다.
    대소문자를 구별한다고 했으므로 문제에 적힌 그대로 옮겨야 한다.

3.  `the` 는 소문자로 두는 점이 눈에 띈다. 눈으로 한 번 더 확인하고 적었다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

x = int(stdin.readline().rstrip())

if x == 0:
    print('YONSEI')
else:
    print('Leading the Way to the Future')
```

<br>

### 💾 느낀점

출력 문자열을 그대로 옮기는 문제라, 대소문자를 한 글자씩 맞춰 보는 것이 전부였다.
짧은 문제일수록 지문을 복사해 오는 쪽이 안전하다고 생각한다.
