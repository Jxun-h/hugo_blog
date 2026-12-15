---
author: ["Jxun-h"]
title: "[BOJ] 15995 잉여역수 구하기 with Python"
date: "2026-12-15 19:47:05+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "정수론", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/15995" target="_blank">BOJ 15995 잉여역수 구하기</a>

<br>

### 💡 조건

1.  서로소인 두 자연수 **a와 m**이 주어진다.

2.  **a × a\* ≡ 1 (mod m)** 을 만족하는 **잉여역수 a\*** 를 구한다.

3.  자연수이면서 가장 작은 값을 출력한다. a, m은 10,000 이하다.

4.  **수학, 정수론 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
3 4
```

#### 실행결과 1

```py
3
```

<br>

### ⌨️ 문제 풀이

1.  잉여역수는 **곱했을 때 m으로 나눈 나머지가 1이 되는 수**다.

2.  가장 작은 값을 찾으면 되므로 1부터 올려 가며 확인했다.

    ```py
    if (a * result) % m == 1:
        print(result)
    ```

3.  a와 m이 서로소라는 조건이 있어 **답이 반드시 존재한다.**
    서로소가 아니면 역수가 없다.

4.  답은 m보다 작으므로 최대 m번만 확인하면 된다. m이 10,000이라 충분히 빠르다.

5.  확장 유클리드 호제법을 쓰면 반복 없이 바로 구할 수 있고,
    m이 소수라면 페르마의 소정리로 `a^(m-2) mod m` 으로도 구한다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

a, m = map(int, stdin.readline().rstrip().split())
result = 1

while 1:
    if (a * result) % m == 1:
        print(result)
        break
    else:
        result += 1
```

<br>

### 💾 느낀점

정의를 그대로 반복문으로 옮기면 끝나는 범위였지만, 왜 서로소 조건이 필요한지는 짚고 넘어갔다.
범위가 커지면 확장 유클리드가 필요해지는 문제라, 정의를 먼저 익혀 두는 단계로 적당했다.
