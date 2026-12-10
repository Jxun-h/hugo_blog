---
author: ["Jxun-h"]
title: "[BOJ] 1392 노래 악보 with Python"
date: "2026-12-10 09:00:15+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/1392" target="_blank">BOJ 1392 노래 악보</a>

<br>

### 💡 조건

1.  악보가 N개 있고 i번째 악보는 B<sub>i</sub>초 동안 이어진다. (1 ≤ N ≤ 100, 각 악보 100초 이하)

2.  0초부터 1번 악보를 시작해 순서대로 이어 부른다.

3.  질문 Q개가 주어지며, 각 질문은 **그 시각에 부르고 있는 악보의 번호**를 묻는다. (1 ≤ Q ≤ 1,000)

4.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
3 5
2
1
3
2
3
4
0
1
```

#### 실행결과 1

```py
2
3
3
1
1
```

<br>

### ⌨️ 문제 풀이

1.  전체 길이가 최대 100 × 100 = 10,000초라 **1초마다 악보 번호를 펼쳐 둬도** 부담이 없다.

2.  악보 번호를 그 길이만큼 반복해 리스트에 쌓는다.

    ```py
    for i in range(1, n + 1):
        for _ in range(int(stdin.readline())):
            ans.append(i)
    ```

3.  그러면 리스트의 **인덱스가 곧 시각**이 된다. 0초가 0번 자리에 들어가므로 변환도 필요 없다.

4.  질문마다 해당 자리의 값을 꺼내 출력하면 끝난다.

    ```py
    print(ans[int(stdin.readline())])
    ```

5.  누적 합을 만들어 이분 탐색으로 찾는 방법도 있지만, 범위가 작아 펼치는 쪽이 훨씬 간단하다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n, m = map(int, stdin.readline().split())

d = {}
ans = []

for i in range(1, n + 1):
    for _ in range(int(stdin.readline())):
        ans.append(i)

for _ in range(m):
    print(ans[int(stdin.readline())])
```

<br>

### 💾 느낀점

질문이 여러 번 들어오는 문제라 미리 답을 만들어 두는 쪽이 유리했다.
범위를 먼저 계산해 보고 펼쳐도 되는지 판단하는 습관이 이런 문제에서 바로 도움이 된다.
