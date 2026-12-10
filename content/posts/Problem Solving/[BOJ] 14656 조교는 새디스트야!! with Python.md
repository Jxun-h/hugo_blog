---
author: ["Jxun-h"]
title: "[BOJ] 14656 조교는 새디스트야!! with Python"
date: "2026-12-10 09:18:05+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/14656" target="_blank">BOJ 14656 조교는 새디스트야!!</a>

<br>

### 💡 조건

1.  학생 수 N과, 현재 줄을 선 순서대로 학생들의 번호가 주어진다. (1 ≤ N ≤ 20,000)

2.  번호는 1부터 N까지이며 중복은 없다.

3.  **자기 번호 자리에 서 있지 않은 학생의 수**를 출력한다.

4.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
5
3 2 5 4 1
```

#### 실행결과 1

```py
3
```

<br>

### ⌨️ 문제 풀이

1.  맞는 자리에 선 학생을 세어 **전체에서 빼는** 방식으로 풀었다.

2.  줄 선 순서와 1부터 N까지의 번호를 `zip` 으로 묶어 짝지어 본다.

    ```py
    for arr_num, step in zip(arr, range(1, n+1)):
        if arr_num == step:
            n -= 1
    ```

3.  두 값이 같으면 제자리이므로 `n` 에서 하나를 뺀다. 남은 `n` 이 곧 맞게 될 학생 수다.

4.  반복에 쓰이는 `range` 는 반복이 시작될 때 한 번 만들어지므로, 안에서 `n` 을 줄여도 도는 횟수는 변하지 않는다.

5.  따로 세는 변수를 두지 않고 전체 수를 깎아 가는 방식이라 변수가 하나 줄었다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n = int(stdin.readline().rstrip())
arr = list(map(int, stdin.readline().rstrip().split()))

for arr_num, step in zip(arr , range(1, n+1)):
    if arr_num == step:
        n -= 1

print(n)
```

<br>

### 💾 느낀점

세어야 할 것이 "틀린 자리" 인데 맞는 자리를 세는 쪽이 조건이 단순해서 그렇게 풀었다.
반복 변수로 쓰는 `range` 가 미리 만들어진다는 점 덕분에 `n` 을 그대로 깎아도 문제가 없었다.
