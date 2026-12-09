---
author: ["Jxun-h"]
title: "[BOJ] 3758 KCPC with Python"
date: "2026-12-09 08:54:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "정렬", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/3758" target="_blank">BOJ 3758 KCPC</a>

<br>

### 💡 조건

1.  팀이 문제 풀이를 제출하면 0~100점을 받고, 한 문제의 최종 점수는 **그 문제의 최고 점수**다.
    한 번도 제출하지 않은 문제는 0점이다.

2.  팀의 최종 점수는 문제별 점수의 합이고, 순위는 **(나보다 점수가 높은 팀 수) + 1** 이다.

3.  점수가 같으면 **제출 횟수가 적은 팀**이 위, 그것도 같으면 **마지막 제출이 빠른 팀**이 위다.

4.  테스트 케이스마다 내 팀의 순위를 출력한다.
    3 ≤ n, k ≤ 100, 3 ≤ m ≤ 10,000 이다.

5.  **정렬 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
2
3 4 3 5
1 1 30
2 3 30
1 2 40
1 2 20
3 1 70
4 4 1 10
1 1 50
2 1 20
1 1 80
3 1 0
1 2 20
2 2 10
4 3 0
2 1 0
2 2 100
1 4 20
```

#### 실행결과 1

```py
1
2
```

<br>

### ⌨️ 문제 풀이

1.  팀마다, 문제마다 **[최고 점수, 제출 횟수, 마지막 제출 순번]** 세 값을 들고 간다.

    ```py
    teams = {x: {y: [0, 0, 0] for y in range(1, k + 1)} for x in range(1, n + 1)}
    ```

2.  로그를 순서대로 읽으며 최고 점수는 `max` 로 갱신하고, 횟수는 1 늘리고,
    순번은 그때의 인덱스로 덮어쓴다. 로그가 시간 순이므로 **덮어쓰면 그게 마지막**이다.

    ```py
    teams[i][j][0] = max(teams[i][j][0], s)
    teams[i][j][1] += 1
    teams[i][j][2] = p
    ```

3.  팀 단위로 합쳐 (총점, 총 제출 수, 마지막 제출 순번)을 만든다.

4.  정렬 기준이 세 개인데 **총점만 내림차순**이라 음수를 붙여 한 번에 처리했다.

    ```py
    answer.sort(key=lambda x: (-x[0], x[1], x[2]))
    ```

5.  정렬한 목록을 앞에서부터 훑어 내 팀을 만나는 자리가 곧 순위다.
    동점 처리를 따로 할 필요가 없는데, 세 기준으로 완전히 줄을 세웠기 때문이다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

for _ in range(int(stdin.readline())):
    n, k, t, m = map(int, stdin.readline().split())

    teams = {x: {y: [0, 0, 0] for y in range(1, k + 1)} for x in range(1, n + 1)}
    answer = []

    for p in range(1, m + 1):
        i, j, s = map(int, stdin.readline().split())
        teams[i][j][0] = max(teams[i][j][0], s)
        teams[i][j][1] += 1
        teams[i][j][2] = p

    for team_num, t_data in teams.items():
        p_total, p_sub, last_sub = 0, 0, 0
        for p_num, p_data in t_data.items():
            p_total += p_data[0]
            p_sub += p_data[1]
            last_sub = max(last_sub, p_data[2])

        answer.append((p_total, p_sub, last_sub, team_num))

    answer.sort(key=lambda x: (-x[0], x[1], x[2]))

    for i in range(n):
        if answer[i][3] == t:
            print(i + 1)
            break
```

<br>

### 💾 느낀점

규칙이 여러 겹이라 복잡해 보이지만, 결국 **무엇을 기록해 둘지**를 정하는 문제였다.
정렬 키에 음수를 섞어 오름차순과 내림차순을 같이 쓰는 방법이 요긴했다.
