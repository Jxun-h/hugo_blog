---
author: ["Jxun-h"]
title: "[BOJ] 3015 오아시스 재결합 with Python"
date: "2026-12-15 21:56:20+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "스택", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/3015" target="_blank">BOJ 3015 오아시스 재결합</a>

<br>

### 💡 조건

1.  줄 서 있는 사람들의 키가 주어진다.

2.  두 사람이 **서로 볼 수 있으려면** 사이에 둘보다 키가 큰 사람이 없어야 한다.

3.  서로 볼 수 있는 **쌍의 수**를 출력한다.

4.  **스택 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
7
2
4
1
2
2
5
1
```

#### 실행결과 1

```py
10
```

<br>

### ⌨️ 문제 풀이

1.  **스택에 (키, 같은 키의 개수)** 를 쌓아 두고 앞에서부터 훑는다.

2.  새 사람보다 **작은 사람은 더 이상 뒤를 볼 수 없으므로** 꺼내면서 쌍을 센다.

    ```py
    while stack and stack[-1][0] < o:
        result += stack.pop()[1]
    ```

3.  **같은 키**는 서로 볼 수 있으므로 개수를 합쳐 두고, 그 개수만큼 쌍을 더한다.
    그 뒤에 더 큰 사람이 남아 있으면 그 사람과의 쌍도 하나 더해진다.

    ```py
    if stack[-1][0] == o:
        cnt = stack.pop()[1]
        result += cnt
        if stack: result += 1
    ```

4.  남아 있는 사람보다 작으면 그 사람과 한 쌍을 이루고 스택에 새로 쌓인다.

5.  모든 쌍을 확인하면 제곱이 되는데, 스택을 쓰면 한 번 훑는 것으로 끝난다.

6.  같은 키 처리가 이 문제에서 가장 헷갈리는 부분이다.

<br>

### 🖥 소스 코드

```py
oasis = [int(input()) for _ in range(int(input()))]

stack = []  # (키, cnt)로 append
result = 0

for o in oasis:

    # 스택 끝 값보다 키 크면 pop
    while stack and stack[-1][0] < o:
        result += stack.pop()[1]

    # 스택이 비어있으면 해당 키 append하고 continue
    if not stack:
        stack.append((o, 1))
        continue

    # 스택 끝 값의 키와 같을 때
    if stack[-1][0] == o:
        cnt = stack.pop()[1]
        result += cnt

        if stack: result += 1
        stack.append((o, cnt + 1))

    # 스택 끝 값의 키보다 작을 때
    else:
        stack.append((o, 1))
        result += 1

# 결과값 출력
print(result)
```

<br>

### 💾 느낀점

키가 같은 사람들을 묶어 세는 부분 때문에 단순한 스택 문제보다 조건이 하나 더 붙었다.
"더 큰 사람이 오면 작은 사람은 뒤를 볼 수 없다"는 성질이 스택을 쓰는 이유라는 점이 분명했다.
