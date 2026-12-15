---
author: ["Jxun-h"]
title: "[BOJ] 6810 ISBN with Python"
date: "2026-12-15 18:46:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "사칙연산", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/6810" target="_blank">BOJ 6810 ISBN</a>

<br>

### 💡 조건

1.  13자리 수의 **1-3 합**은 자릿수에 1과 3을 번갈아 곱해 더한 값이다.

2.  앞의 10자리는 항상 **9780921418** 로 고정이고, **마지막 세 자리**만 입력으로 주어진다.

3.  그 수의 1-3 합을 `The 1-3-sum is N` 형식으로 출력한다.

4.  **구현, 사칙연산 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
9
4
8
```

#### 실행결과 1

```py
The 1-3-sum is 120
```

<br>

### ⌨️ 문제 풀이

1.  앞 10자리가 고정이므로 그 부분의 합은 **미리 계산해 둘 수 있다.**
    9·7·8·0·9·2·1·4·1·8에 1과 3을 번갈아 곱해 더하면 91이다.

2.  11번째 자리는 1을, 12번째는 3을, 13번째는 1을 곱한다.

    ```py
    print("The 1-3-sum is", 91 + a + b * 3 + c)
    ```

3.  고정된 부분을 상수로 두면 자릿수를 다시 훑지 않아도 된다.

4.  `print` 에 값을 쉼표로 넘기면 사이에 빈칸이 하나 들어간다. 출력 형식과 맞는다.

5.  고정 부분까지 문자열로 이어 붙여 13자리를 만들고 전부 훑어도 결과는 같다.

<br>

### 🖥 소스 코드

```py
from sys import stdin
a = int(stdin.readline())
b = int(stdin.readline())
c = int(stdin.readline())
print("The 1-3-sum is", 91 + a + b * 3 + c)
```

<br>

### 💾 느낀점

문제에서 앞자리를 고정해 준 덕분에 미리 더해 둔 값을 상수로 쓸 수 있었다.
입력에 따라 변하지 않는 부분을 먼저 계산해 두는 것은 다른 문제에서도 쓸 수 있는 방식이다.
