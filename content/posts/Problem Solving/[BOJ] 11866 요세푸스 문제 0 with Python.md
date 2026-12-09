---
author: ["Jxun-h"]
title: "[BOJ] 11866 요세푸스 문제 0 with Python"
date: "2026-12-09 17:15:15+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "큐", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/11866" target="_blank">BOJ 11866 요세푸스 문제 0</a>

<br>

### 💡 조건

1.  1번부터 N번까지 N명이 원을 이루어 앉아 있고 양의 정수 K가 주어진다. (1 ≤ K ≤ N ≤ 1,000)

2.  순서대로 **K번째 사람을 제거**하고, 남은 사람들로 원을 다시 이어 같은 과정을 반복한다.

3.  모두 제거될 때까지 반복했을 때의 **제거 순서**가 (N, K)-요세푸스 순열이다.

4.  `<3, 6, 2, 7, 5, 1, 4>` 와 같은 형식으로 출력한다.

5.  **구현, 큐 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
7 3
```

#### 실행결과 1

```py
<3, 6, 2, 7, 5, 1, 4>
```

<br>

### ⌨️ 문제 풀이

1.  원을 **리스트 하나**로 두고, 제거할 자리의 인덱스를 직접 계산하는 방식으로 풀었다.

2.  현재 위치 `pos` 에서 K번째는 `(pos + K - 1)` 번째이고, 원이므로 남은 인원 수로 나눈 나머지를 쓴다.

    ```py
    idx = (pos + (b - 1)) % mod
    res.append(str(arr.pop(idx)))
    ```

3.  `pop` 으로 빼면 뒤쪽이 한 칸씩 당겨지므로, **다음 시작 위치는 방금 뺀 자리 그대로**가 된다.

4.  사람을 뺄 때마다 나머지 연산에 쓸 `mod` 를 남은 인원 수로 갱신한다.

5.  출력 형식에 맞춰 문자열로 모아 두었다가 `', '.join` 으로 잇고 꺾쇠를 씌운다.

    ```py
    ans = ', '.join(res)
    print('<'+ans+'>')
    ```

6.  N이 1,000까지라 `pop` 이 중간에서 일어나도 전체 비용이 문제되지 않는다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

a, b = map(int, stdin.readline().split())
mod, pos = a, 0
arr = [i for i in range(1, a + 1)]
res = []

while arr:
    idx = (pos + (b - 1)) % mod
    res.append(str(arr.pop(idx)))
    pos = idx
    mod = len(arr)

ans = ', '.join(res)
print('<'+ans+'>')
```

<br>

### 💾 느낀점

큐를 K-1번 돌려서 푸는 방법이 정석이지만, 인덱스를 직접 계산하는 쪽이 코드가 짧아 그렇게 풀었다.
`pop` 뒤에 뒤쪽이 당겨진다는 점 덕분에 다음 위치를 따로 조정하지 않아도 된다는 게 이 풀이의 요점이다.
