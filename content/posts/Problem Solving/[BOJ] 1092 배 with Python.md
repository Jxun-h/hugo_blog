---
author: ["Jxun-h"]
title: "[BOJ] 1092 배 with Python"
date: "2026-12-08 10:04:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "그리디 알고리즘", "정렬", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/1092" target="_blank">BOJ 1092 배</a>

<br>

### 💡 조건

1.  항구에는 **크레인이 N대** 있고 1분에 박스를 하나씩 배에 실을 수 있다. 모든 크레인은 **동시에** 움직인다.

2.  각 크레인은 **무게 제한**이 있다. 이 제한보다 무거운 박스는 움직일 수 없다.

3.  **모든 박스를 배로 옮기는 데 드는 시간의 최솟값**을 구한다.

4.  첫째 줄에 N(50 이하)이, 둘째 줄에 각 크레인의 무게 제한이 주어진다.

5.  셋째 줄에 박스의 수 M(10,000 이하)이, 넷째 줄에 각 박스의 무게가 주어진다.  
    값은 모두 1,000,000 이하다.

6.  모든 박스를 옮길 수 없으면 **-1** 을 출력한다.

7.  **그리디 알고리즘, 정렬 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
3
6 8 9
5
2 5 2 4 7
```

#### 실행결과 1

```py
2
```

<br>

### ⌨️ 문제 풀이

1.  **가장 무거운 박스가 가장 센 크레인보다 무거우면** 영영 못 옮긴다. 먼저 걸러낸다.

    ```py
    if max(box) > max(limit):
        print(-1)
    ```

2.  옮길 수 있다면, **센 크레인은 무거운 박스를 맡는 것**이 최적이다.  
    가벼운 박스는 아무 크레인이나 들 수 있기 때문이다.

3.  그래서 크레인과 박스를 **모두 내림차순으로 정렬**한다.

    ```py
    limit.sort(reverse=True)
    box.sort(reverse=True)
    ```

4.  1분 동안 크레인마다 **자기가 들 수 있는 가장 무거운 박스**를 하나씩 집는다.

    ```py
    for l in limit:
        for b in box:
            if l >= b:
                box.remove(b)
                break
    ```

5.  박스가 내림차순이라 앞에서부터 보다가 처음 들 수 있는 것이 **가장 무거운 것**이다.

6.  한 바퀴가 1분이므로 `cnt` 를 1 늘린다. 박스가 다 없어질 때까지 반복한다.

7.  크레인이 50대, 박스가 1만 개라 최악의 경우 1만 분이 걸린다.  
    한 분마다 박스 목록을 훑으므로 비용이 꽤 든다.

8.  `box.remove(b)` 는 값으로 지우므로 같은 무게가 여러 개면 **앞의 것 하나**만 지워진다. 결과는 같다.

9.  정렬을 해 두면 "센 크레인에 무거운 박스"라는 그리디가 자연스럽게 구현된다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n = int(stdin.readline())
limit = list(map(int, stdin.readline().split()))

m = int(stdin.readline())
box = list(map(int, stdin.readline().split()))

limit.sort(reverse=True)
box.sort(reverse=True)

cnt = 0

if max(box) > max(limit):
    print(-1)
else:
    while box:
        if not box:
            break

        for l in limit:
            for b in box:
                if l >= b:
                    box.remove(b)
                    break
        cnt += 1
    print(cnt)
```

<br>

### 💾 느낀점

1.  **"센 크레인은 무거운 박스를"** 이라는 교환 논증이 이 문제의 핵심이었다.  
    반대로 배정하면 손해라는 걸 생각하면 바로 납득이 된다.

2.  정렬 두 번으로 그리디가 거의 다 구현됐다.  
    조건이 `l >= b` 하나뿐이라 코드가 짧았다.

3.  반복하면서 리스트에서 원소를 지우는 구조라 비용이 걱정됐는데, 박스가 1만 개라 통과했다.  
    인덱스로 관리했으면 더 빨랐을 것이다.

4.  -1 판정을 먼저 해 두니 본 로직에서 무한 반복을 걱정하지 않아도 됐다.
