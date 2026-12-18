---
author: ["Jxun-h"]
title: "[BOJ] 21300 Bottle Return with Python"
date: "2026-12-18 09:50:10+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "사칙연산", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/21300" target="_blank">BOJ 21300 Bottle Return</a>

<br>

### 💡 조건

1.  빈 용기 6종류의 개수가 공백으로 구분되어 한 줄에 주어진다.

2.  용기 종류와 무관하게 **개당 5센트**를 환급받는다.

3.  총 환급 금액(센트)을 출력한다.

4.  **수학, 사칙연산 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
0 0 0 23 3 100
```

#### 실행결과 1

```py
630
```

<br>

### ⌨️ 문제 풀이

1.  한 줄에 들어오는 6개의 정수를 `map(int, stdin.readline().split())` 으로 읽는다.

2.  리스트 컴프리헨션으로 각 개수 `x` 에 `5` 를 곱한 뒤 `sum` 으로 합산해 출력한다.

    ```py
    print(sum([x * 5 for x in list(map(int, stdin.readline().split()))]))
    ```

3.  모든 용기의 단가가 같으므로 전부 더한 뒤 마지막에 5를 한 번만 곱해도 결과는 같다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

print(sum([x * 5 for x in list(map(int, stdin.readline().split()))]))
```

<br>

### 💾 느낀점

지문이 길게 쓰여 있지만 결국 여섯 수를 모두 5배 해서 더하는 문제였다.
단가가 전부 같다는 문장만 정확히 읽어 내면 한 줄로 정리된다.
