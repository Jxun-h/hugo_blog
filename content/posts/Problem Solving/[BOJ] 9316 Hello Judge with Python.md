---
author: ["Jxun-h"]
title: "[BOJ] 9316 Hello Judge with Python"
date: "2026-12-15 18:50:20+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/9316" target="_blank">BOJ 9316 Hello Judge</a>

<br>

### 💡 조건

1.  N이 주어진다.

2.  `Hello World, Judge i!` 를 **N줄**에 걸쳐 출력한다. i는 줄 번호다.

3.  N은 1 이상 200 이하다.

4.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
3
```

#### 실행결과 1

```py
Hello World, Judge 1!
Hello World, Judge 2!
Hello World, Judge 3!
```

<br>

### ⌨️ 문제 풀이

1.  1부터 N까지 돌면서 번호를 끼워 넣어 출력한다.

    ```py
    for step in range(1, int(input()) + 1):
        print('Hello World, Judge {}!'.format(step))
    ```

2.  `range` 를 1부터 시작하게 두면 번호를 따로 더하지 않아도 된다.

3.  쉼표와 느낌표 위치까지 그대로 맞춰야 한다.

<br>

### 🖥 소스 코드

```py
for step in range(1, int(input()) + 1):
    print('Hello World, Judge {}!'.format(step))
```

<br>

### 💾 느낀점

반복 범위를 1부터 두느냐 0부터 두느냐에 따라 안쪽 식이 달라지는데, 이 문제에서는 1부터가 편했다.
출력 형식이 고정된 문제는 문장을 먼저 정확히 옮겨 적고 나머지를 채우는 편이 빠르다.
