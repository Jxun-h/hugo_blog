---
author: ["Jxun-h"]
title: "[BOJ] 14889 스타트와 링크 with Python"
date: "2026-12-08 09:16:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "백트래킹", "브루트포스", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/14889" target="_blank">BOJ 14889 스타트와 링크</a>

<br>

### 💡 조건

1.  N명을 **스타트 팀과 링크 팀**으로 나누려고 한다. N은 짝수이고 **각 팀의 인원은 N/2명**이다.

2.  능력치 **Sᵢⱼ** 는 i번 사람과 j번 사람이 같은 팀에 속했을 때 팀에 더해지는 능력치다.

3.  팀의 능력치는 **팀에 속한 모든 쌍에 대해 Sᵢⱼ 와 Sⱼᵢ 를 더한 값**이다.

4.  첫째 줄에 N(4 ≤ N ≤ 20, N은 짝수)이 주어지고, 둘째 줄부터 N개의 줄에 S가 주어진다.  
    Sᵢᵢ 는 항상 0이고 나머지는 1 이상 100 이하이다.

5.  첫째 줄에 **스타트 팀과 링크 팀의 능력치 차이의 최솟값**을 출력한다.

6.  **백트래킹, 브루트포스 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
4
0 1 2 3
4 0 5 6
7 1 0 2
3 4 5 0
```

#### 실행결과 1

```py
0
```

<br>

### ⌨️ 문제 풀이

1.  N이 **20 이하**이므로 N/2 명을 고르는 조합이 많아야 C(20, 10) = 184,756 가지다. 전부 봐도 된다.

2.  `combinations` 로 **스타트 팀에 들어갈 N/2 명**을 뽑는다.  
    나머지가 자동으로 링크 팀이 된다.

    ```py
    for team in list(comb(team_numbers, n // 2)):
        skill_team = team
        link_team = tuple(set(team_numbers) - set(skill_team))
    ```

3.  팀의 능력치는 **같은 팀 안의 모든 순서쌍을 더한 것**과 같다.  
    Sᵢⱼ 와 Sⱼᵢ 를 둘 다 더하라는 말이 곧 순서쌍 전부를 더하라는 뜻이다.

4.  그래서 팀원 두 명을 이중으로 돌며 그대로 더하면 된다. 자기 자신끼리는 Sᵢᵢ = 0 이라 더해도 영향이 없다.

    ```py
    for j in range(n // 2):
        r = skill_team[j]
        for j in skill_team:
            s_score += arr[r - 1][j - 1]
    ```

5.  번호가 1부터라 배열 인덱스로 쓸 때 1을 뺀다.

6.  두 팀의 점수를 구해 차이의 절댓값을 `res` 와 비교해 최솟값으로 갱신한다.

7.  조합을 뽑는 방식이라 "같은 분할을 두 번 보는" 낭비가 생긴다.  
    `{1,2}` 와 `{3,4}` 는 서로 뒤집힌 같은 분할이기 때문이다. 그래도 18만 가지라 그냥 돌렸다.

8.  1번 사람을 항상 스타트 팀에 고정하면 절반으로 줄일 수 있다.

9.  각 조합마다 점수 계산이 (N/2)² 번이라 전체는 약 1,800만 번이다. 파이썬에서도 돌아간다.

<br>

### 🖥 소스 코드

```py
from sys import stdin
from itertools import combinations as comb

n = int(stdin.readline().rstrip())
arr = []
team_numbers = [x for x in range(1, n + 1)]
for i in range(n):
    arr.append(list(map(int, stdin.readline().split())))

res = 1e9

for team in list(comb(team_numbers, n // 2)):
    skill_team = team
    link_team = tuple(set(team_numbers) - set(skill_team))

    s_score = 0
    for j in range(n // 2):
        r = skill_team[j]
        for j in skill_team:
            s_score += arr[r - 1][j - 1]

    l_score = 0
    for j in range(n // 2):
        r = link_team[j]
        for j in link_team:
            l_score += arr[r - 1][j - 1]

    res = min(res, abs(s_score - l_score))

print(res)
```

<br>

### 💾 느낀점

1.  **"팀의 능력치"의 정의를 순서쌍 전부의 합**으로 바꿔 읽는 순간 계산이 단순해졌다.  
    Sᵢⱼ 와 Sⱼᵢ 를 따로 생각하면 조건이 복잡해 보인다.

2.  C(20, 10) 이 18만 정도라는 감이 있어야 "전부 돌려도 된다"는 결론이 나온다.  
    조합 수를 어림잡는 연습이 필요하다고 느꼈다.

3.  1번 사람을 고정하면 절반으로 줄어드는데 그냥 전부 돌렸다.  
    시간이 남으니 안전한 쪽을 택했지만, 조금만 커졌어도 필요한 최적화였다.

4.  안쪽 반복에서 바깥 변수 `j` 를 다시 써 버린 게 눈에 걸린다.  
    돌아가긴 하지만 읽는 사람을 헷갈리게 하는 코드다.
