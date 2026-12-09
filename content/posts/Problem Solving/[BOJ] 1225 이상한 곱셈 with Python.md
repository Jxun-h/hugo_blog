---
author: ["Jxun-h"]
title: "[BOJ] 1225 이상한 곱셈 with Python"
date: "2026-12-09 09:16:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "문자열", "수학", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/1225" target="_blank">BOJ 1225 이상한 곱셈</a>

<br>

### 💡 조건

1.  A에서 한 자리, B에서 한 자리를 뽑아 곱하는 **모든 조합의 합**을 구한다.
    A가 n자리, B가 m자리면 조합은 n × m개다.

2.  두 수는 모두 **10,000자리를 넘지 않는** 음이 아닌 정수다.

3.  **문자열, 수학 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
123 45
```

#### 실행결과 1

```py
54
```

<br>

### ⌨️ 문제 풀이

1.  정의 그대로 **두 수의 자리를 이중 반복**으로 돌며 곱해 더한다.

    ```py
    for i in a:
        for j in b:
            ans += (int(i) * int(j))
    ```

2.  자릿수가 커서 수로 받으면 안 되고 **문자열로 받아** 한 글자씩 다뤄야 한다.

3.  다만 10,000자리 × 10,000자리면 **1억 번** 반복이다.
    실제로 그 크기로 돌려 보니 11.4초가 걸렸다.

4.  식을 정리하면 훨씬 간단해진다.
    A의 각 자리가 B의 모든 자리와 한 번씩 곱해지므로 분배법칙으로 묶이고,
    결국 **(A의 자릿수 합) × (B의 자릿수 합)** 과 같다.

    ```py
    print(sum(int(c) for c in a) * sum(int(c) for c in b))
    ```

5.  그러면 두 수를 한 번씩만 훑으면 되어 자릿수에 선형으로 끝난다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

a, b = stdin.readline().split()
ans = 0
for i in a:
    for j in b:
        ans += (int(i) * int(j))
print(ans)
```

<br>

### 💾 느낀점

정의를 그대로 옮기면 바로 답이 나오지만 **크기를 보면 식을 정리해야 하는** 문제였다.
"모든 조합의 곱의 합"이 "합의 곱"으로 접히는 모양은 다른 문제에서도 자주 나온다.
