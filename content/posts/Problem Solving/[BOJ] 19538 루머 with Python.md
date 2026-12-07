---
author: ["Jxun-h"]
title: "[BOJ] 19538 루머 with Python"
date: "2026-12-07 18:34:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "BFS", "그래프 이론", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/19538" target="_blank">BOJ 19538 루머</a>

<br>

### 💡 조건

1.  루머는 **최초 유포자**로부터 시작한다. 최초 유포자는 여러 명일 수 있고, 최초 유포자를 제외하고 스스로 루머를 만들어 믿는 사람은 없다.

2.  매분 루머를 믿는 사람은 **모든 주변인에게 루머를 동시에 퍼뜨리며**, 군중 속 사람은 **주변인의 절반 이상이 루머를 믿을 때** 본인도 루머를 믿는다.

3.  루머를 믿는 순간부터 다른 말은 듣지 않기 때문에 **한번 믿은 루머는 계속 믿는다.**

4.  첫째 줄에 사람의 수 N이 주어진다. (1 ≤ N ≤ 200,000)

5.  둘째 줄부터 N개의 줄에 i번 사람의 주변인들의 번호와 **입력의 마지막을 나타내는 0**이 주어진다.  
    전체 양방향 주변인 관계는 1,000,000개를 넘지 않는다.

6.  다음 줄에 최초 유포자의 수 M이, 마지막 줄에 최초 유포자의 번호가 주어진다.

7.  N개의 정수를 출력한다. tᵢ는 i번 사람이 루머를 **처음 믿기 시작한 시간**이며, 끝까지 믿지 않으면 **-1** 이다.

8.  **BFS, 그래프 이론 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
7
2 3 0
1 3 0
1 2 4 0
3 5 0
4 0
0
0
2
1 6
```

#### 실행결과 1

```py
0 1 2 3 4 0 -1
```

#### 예제 2

```py
7
2 4 0
1 3 0
2 5 0
1 5 6 0
3 4 6 7 0
4 5 7 0
5 6 0
1
6
```

#### 실행결과 2

```py
4 4 3 3 2 0 1
```

<br>

### ⌨️ 문제 풀이

1.  보통의 BFS 와 다른 점은 **이웃 하나가 믿는다고 바로 믿지 않는다**는 것이다.  
    **주변인의 절반 이상**이 믿어야 비로소 믿는다.

2.  그래서 **분 단위로 끊어서** 처리해야 한다. 같은 분에 믿게 된 사람들을 한꺼번에 다음 단계로 넘긴다.

3.  `start` 는 이번 분에 루머를 믿고 있는 사람들, `que` 는 다음 분에 믿게 될 사람들을 담는다.

4.  `start` 에서 한 명씩 꺼내 그 사람의 주변인 `i` 를 본다. 이미 믿고 있으면(`time[i] != -1`) 건너뛴다.

5.  아직 안 믿는 사람이면 **그 사람의 주변인 중 몇 명이 믿고 있는지** 세어 본다.

    ```py
    for j in range(leng):
        if time[people[i][j]] != -1:
            count += 1
    ```

6.  `leng > count * 2` 이면 아직 절반이 안 된 것이라 넘어간다.  
    반대로 `count * 2 >= leng` 이면 믿게 되므로 `que` 에 넣는다.

7.  `start` 가 비는 순간이 **1분이 끝나는 시점**이다. 그때 `que` 에 모인 사람들의 시간을 `time[index] + 1` 로 적고 `start` 로 옮긴다.

    ```py
    if not start:
        while que:
            tmp = que.popleft()
            time[tmp] = time[index] + 1
            start.append(tmp)
    ```

8.  이 구조 때문에 **같은 분에 믿게 된 사람끼리는 서로를 세어 주지 않는다.** "동시에 퍼뜨린다"가 그대로 지켜진다.

9.  `time` 은 0번 칸을 빼고 1번부터 출력한다. 끝까지 -1 인 사람은 루머를 믿지 않은 사람이다.

<br>

### 🖥 소스 코드

```py
from collections import deque
n=int(input())
people=[]
for i in range(n):
    t=list(map(int,input().split()))
    t.pop()
    people.append(t)
people.insert(0,[])
m=int(input())
start=list(map(int,input().split()))

time=[-1]*(n+1)
for i in start:
    time[i]=0

start=deque(start)
que=deque([])
while(start):
    index=start.popleft()
    temp=people[index]
    move=[]
    for i in temp:
        count=0
        if time[i]!=-1:
            continue 
        leng=len(people[i])
        for j in range(leng):
            if time[people[i][j]]!=-1:
                count+=1
        if leng>count*2:
            continue
        que.append(i)
    if not start:
        while(que):
            tmp=que.popleft()
            time[tmp]=time[index]+1
            start.append(tmp)

time.remove(time[0])
print(*time)
```

<br>

### 💾 느낀점

1.  **"절반 이상"이라는 조건 하나로 평범한 BFS 가 아니게** 됐다.  
    한 사람을 여러 번 들여다봐야 해서 방문 처리만으로는 부족했다.

2.  같은 분에 믿게 된 사람들이 서로에게 영향을 주면 안 된다는 게 제일 중요했다.  
    분 단위로 끊어 놓지 않으면 시간이 한 칸씩 당겨진다.

3.  주변인을 셀 때마다 그 사람의 이웃을 전부 다시 세는 게 비효율적이다.  
    믿는 이웃 수를 따로 들고 다녔으면 더 빨랐을 텐데, 관계가 100만 개라 아슬아슬하게 들어갔다.

4.  N이 20만이라 재귀는 애초에 못 쓴다.  
    큐 두 개로 단계를 나누는 방식이 이런 문제에서 계속 쓰이는 것 같다.
