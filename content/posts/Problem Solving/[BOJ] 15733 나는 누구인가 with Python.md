---
author: ["Jxun-h"]
title: "[BOJ] 15733 나는 누구인가 with Python"
date: "2026-12-10 09:30:05+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/15733" target="_blank">BOJ 15733 나는 누구인가</a>

<br>

### 💡 조건

1.  입력이 없다.

2.  **`I'm Sexy`** 를 출력한다.

3.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py

```

#### 실행결과 1

```py
I'm Sexy
```

<br>

### ⌨️ 문제 풀이

1.  출력 한 줄이 전부인데, 문자열 안에 **작은따옴표**가 들어 있다는 점만 주의하면 된다.

2.  작은따옴표로 감쌀 때는 역슬래시로 막아 준다.

    ```py
    print('I\'m Sexy')
    ```

3.  큰따옴표로 감싸면 역슬래시 없이 `"I'm Sexy"` 로 적을 수도 있다.

4.  따옴표를 막지 않으면 문자열이 거기서 끊겨 문법 오류가 난다.

<br>

### 🖥 소스 코드

```py
print('I\'m Sexy')
```

<br>

### 💾 느낀점

따옴표가 섞인 문자열을 어떻게 적을지 묻는 문제였다.
역슬래시로 막는 방법과 바깥 따옴표를 바꾸는 방법 중에서는 후자가 더 읽기 쉬웠을 것 같다.
