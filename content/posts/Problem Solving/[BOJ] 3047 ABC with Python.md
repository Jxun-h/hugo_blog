---
author: ["Jxun-h"]
title: "[BOJ] 3047 ABC with Python"
date: "2026-12-15 18:12:20+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "정렬", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/3047" target="_blank">BOJ 3047 ABC</a>

<br>

### 💡 조건

1.  세 수가 주어지는데 **순서는 A, B, C가 아닐 수도 있다.** A < B < C 다.

2.  둘째 줄에 A·B·C로 이루어진 세 글자가 주어진다.

3.  그 **글자 순서대로** 세 수를 출력한다.

4.  세 수는 100 이하의 자연수다.

5.  **구현, 정렬 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
1 5 3
ABC
```

#### 실행결과 1

```py
1 3 5 
```

#### 예제 2

```py
6 4 2
CAB
```

#### 실행결과 2

```py
6 2 4 
```

<br>

### ⌨️ 문제 풀이

1.  A < B < C 이므로 세 수를 **정렬하면** 작은 것부터 A, B, C가 된다.

    ```py
    s.sort()
    ```

2.  둘째 줄의 글자를 하나씩 보면서 A면 첫 번째, B면 두 번째, C면 세 번째 값을 찍는다.

    ```py
    if i == "A":
        print(s[0], end=" ")
    ```

3.  글자를 인덱스로 바꾸는 방식(`ord(i) - ord('A')`)을 쓰면 조건문 없이도 된다.

4.  출력이 한 줄이라 `end=" "` 로 이어 찍었다. 줄 끝 공백은 채점에 영향이 없었다.

<br>

### 🖥 소스 코드

```py
s = list(map(int, input().split()))
abc = list(input())
s.sort()
for i in abc:
    if i == "A":
        print(s[0], end=" ")
    elif i == "B":
        print(s[1], end=" ")
    else:
        print(s[2], end=" ")
```

<br>

### 💾 느낀점

크기 순서가 보장돼 있다는 조건을 보고 정렬 한 번으로 끝난다는 걸 알았다.
글자를 인덱스로 바꾸는 방법도 있지만, 조건문으로 적어 두면 무엇을 찍는지가 눈에 더 잘 보인다.
