---
author: ["Jxun-h"]
title: "[BOJ] 11719 그대로 출력하기 2 with Python"
date: "2026-12-09 10:35:05+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "문자열", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/11719" target="_blank">BOJ 11719 그대로 출력하기 2</a>

<br>

### 💡 조건

1.  입력받은 대로 그대로 출력한다.

2.  **빈 줄이 주어질 수도 있고**, 각 줄의 앞뒤에 공백이 있을 수도 있다.

3.  입력은 최대 100줄이고 각 줄은 100글자를 넘지 않는다.

4.  **문자열 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
Hello

Baekjoon     
   Online Judge
```

#### 실행결과 1

```py
Hello

Baekjoon     
   Online Judge
```

<br>

### ⌨️ 문제 풀이

1.  앞 문제와 달리 **빈 줄도 입력의 일부**다.
    그래서 빈 줄을 끝 신호로 쓸 수 없다.

2.  대신 `stdin` 을 **그대로 반복**하면 된다.
    파일 객체를 돌리면 줄 단위로 꺼내 주고, 입력이 끝나면 반복도 끝난다.

    ```py
    for s in stdin:
        print(s, end='')
    ```

3.  꺼낸 줄에는 **개행이 그대로 붙어 있다.**
    그래서 `print` 가 개행을 또 붙이지 않도록 `end=''` 를 준다.

4.  공백도 손대지 않아야 하므로 `rstrip()` 을 걸지 않는다.
    앞뒤 공백까지 그대로 내보내야 하기 때문이다.

5.  결국 아무 가공 없이 통째로 흘려보내는 것이 조건에 가장 맞는 방법이었다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

for s in stdin:
    print(s, end='')
```

<br>

### 💾 느낀점

앞 문제에서 쓰던 `rstrip()` 이 여기서는 오히려 답을 망가뜨린다는 점이 재미있었다.
습관처럼 붙이던 처리가 조건에 따라 독이 될 수 있다는 걸 확인했다.
