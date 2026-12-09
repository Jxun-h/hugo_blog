---
author: ["Jxun-h"]
title: "[BOJ] 10807 개수 세기 with Python"
date: "2026-12-09 11:07:30+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/10807" target="_blank">BOJ 10807 개수 세기</a>

<br>

### 💡 조건

1.  N개의 정수가 주어진다.

2.  그중 **정수 v가 몇 개**인지 출력한다.

3.  1 ≤ N ≤ 100 이고 정수와 v는 -100 이상 100 이하다.

4.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
11
1 4 1 2 4 2 4 2 3 4 4
2
```

#### 실행결과 1

```py
3
```

#### 예제 2

```py
11
1 4 1 2 4 2 4 2 3 4 4
5
```

#### 실행결과 2

```py
0
```

<br>

### ⌨️ 문제 풀이

1.  리스트에 들어 있는 개수를 세는 것이므로 `count` 한 번이면 된다.

    ```py
    print(arr.count(int(stdin.readline())))
    ```

2.  입력이 세 줄이라 순서대로 읽는다.
    첫 줄의 N은 리스트 길이로 대신할 수 있어 쓰지 않지만, **읽어서 넘겨야** 다음 줄이 밀리지 않는다.

3.  찾을 값 v는 세 번째 줄이므로 `count` 의 인자 자리에서 바로 읽었다.

4.  비교할 값도 정수로 바꿔야 한다. 문자열과 정수는 서로 같지 않다고 판정된다.

5.  N이 100 이하라 직접 세는 반복문을 써도 차이는 없다.

<br>

### 🖥 소스 코드

```py
from sys import stdin
n = int(stdin.readline())
arr = list(map(int, stdin.readline().split()))
print(arr.count(int(stdin.readline())))
```

<br>

### 💾 느낀점

표준 함수 하나로 끝나는 문제지만, 세 줄짜리 입력을 어떤 순서로 읽을지가 의외로 헷갈린다.
쓰지 않는 값도 읽어서 버려야 한다는 점만 기억하면 실수가 줄어든다.
