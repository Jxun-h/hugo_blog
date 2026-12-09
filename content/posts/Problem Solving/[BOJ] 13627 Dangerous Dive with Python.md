---
author: ["Jxun-h"]
title: "[BOJ] 13627 Dangerous Dive with Python"
date: "2026-12-09 17:24:25+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/13627" target="_blank">BOJ 13627 Dangerous Dive</a>

<br>

### 💡 조건

1.  임무에 나간 지원자 수 N과 돌아온 지원자 수 R이 주어진다. (1 ≤ R ≤ N ≤ 10<sup>4</sup>)

2.  지원자는 1번부터 N번까지 번호를 가지며, 둘째 줄에 **돌아온 지원자들의 번호**가 주어진다.

3.  **돌아오지 못한 지원자의 번호**를 오름차순으로 출력하고, 번호마다 뒤에 공백을 하나 둔다.

4.  모두 돌아왔다면 `*` 를 출력한다.

5.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
5 3
3 1 5
```

#### 실행결과 1

```py
2 4 
```

#### 예제 2

```py
6 6
6 1 3 2 5 4
```

#### 실행결과 2

```py
*
```

<br>

### ⌨️ 문제 풀이

1.  1번부터 N번까지 차례로 보며 **돌아온 명단에 없는 번호**를 모으면 된다.

    ```py
    for i in range(1, n + 1):
        if i not in arr:
            result.append(i)
    ```

2.  번호를 작은 것부터 확인하므로 결과가 자연히 오름차순이 된다.

3.  출력은 번호마다 뒤에 공백을 붙여야 하므로 `end=" "` 로 찍고 마지막에 줄바꿈을 넣었다.

4.  한 명도 없으면 `*` 를 출력한다. 리스트가 비었는지로 바로 판단할 수 있다.

5.  명단을 리스트로 두고 `in` 으로 찾기 때문에 확인 비용이 명단 길이에 비례한다.
    집합으로 바꾸면 그 부분이 한 번에 끝나지만, 제출한 코드는 리스트 그대로 두었다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n, r = map(int, stdin.readline().rstrip().split())
arr = list(map(int, stdin.readline().split()))
result = []
for i in range(1, n + 1):
    if i not in arr:
        result.append(i)

if result:
    for i in result:
        print(i, end=" ")
    print()
else:
    print('*')
```

<br>

### 💾 느낀점

차집합을 구하는 문제라 자료구조만 바꾸면 더 빨라지는 구조였는데, 제출 당시에는 범위를 보고 그냥 넘어갔던 것 같다.
출력 형식이 "번호마다 뒤에 공백"이라는 점이 조금 특이해서 그 부분을 예제로 확인했다.
