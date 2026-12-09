---
author: ["Jxun-h"]
title: "[BOJ] 10093 숫자 with Python"
date: "2026-12-09 10:51:20+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/10093" target="_blank">BOJ 10093 숫자</a>

<br>

### 💡 조건

1.  두 정수 A와 B가 주어진다.

2.  **두 수 사이에 있는 정수**를 모두 구한다. 양 끝은 포함하지 않는다.

3.  첫 줄에 개수를, 둘째 줄에 오름차순으로 출력한다.

4.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
8 14
```

#### 실행결과 1

```py
5
9 10 11 12 13
```

<br>

### ⌨️ 문제 풀이

1.  어느 쪽이 큰지 알 수 없으므로 `min` 과 `max` 로 **작은 쪽과 큰 쪽을 먼저 정한다.**

2.  양 끝을 빼야 하므로 범위는 작은 쪽 **다음**부터 큰 쪽 **직전**까지다.

    ```py
    for i in range(min(a, b) + 1, max(a, b)):
        ans.append(i)
    ```

3.  `range` 는 끝 값을 포함하지 않으므로 큰 쪽에는 1을 더하지 않는다.

4.  두 수가 같거나 붙어 있으면 범위가 비어 개수가 0이 된다.
    이때 둘째 줄은 빈 줄이 되는데, 그대로 출력하면 된다.

5.  개수는 `len`, 값들은 `print(*ans)` 로 공백을 사이에 두고 한 번에 출력한다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

a, b= map(int, stdin.readline().split())
ans = []
for i in range(min(a, b) + 1, max(a, b)):
    ans.append(i)

print(len(ans))
print(*ans)
```

<br>

### 💾 느낀점

어느 쪽이 큰지 모를 때 `min` 과 `max` 로 먼저 정리해 두면 조건문이 통째로 사라진다.
범위가 비는 경우를 따로 처리하지 않아도 `range` 가 알아서 아무것도 내놓지 않는다는 점도 편했다.
