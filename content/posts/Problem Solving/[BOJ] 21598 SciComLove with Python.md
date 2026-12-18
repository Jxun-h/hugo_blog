---
author: ["Jxun-h"]
title: "[BOJ] 21598 SciComLove with Python"
date: "2026-12-18 09:50:30+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/21598" target="_blank">BOJ 21598 SciComLove</a>

<br>

### 💡 조건

1.  정수 **N** (1 ≤ N ≤ 2)이 주어진다.

2.  문자열 `SciComLove` 를 **N번** 줄을 바꾸어 출력한다.

3.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
1
```

#### 실행결과 1

```py
SciComLove
```

#### 예제 2

```py
2
```

#### 실행결과 2

```py
SciComLove
SciComLove
```

<br>

### ⌨️ 문제 풀이

1.  `int(input())` 으로 반복 횟수를 입력받는다.

2.  `for _ in range(...)` 반복문으로 횟수만큼 `'SciComLove'` 를 출력한다.

    ```py
    for _ in range(int(input())):
        print('SciComLove')
    ```

3.  대소문자 표기만 틀리지 않게 그대로 적으면 된다.

<br>

### 🖥 소스 코드

```py
for _ in range(int(input())):
    print('SciComLove')
```

<br>

### 💾 느낀점

입력받은 횟수만큼 정해진 문자열을 반복 출력하는 단순한 문제였다.
문자열의 대소문자 철자만 한 번 더 확인하고 제출했다.
