---
author: ["Jxun-h"]
title: "[BOJ] 16727 ICPC with Python"
date: "2026-12-10 09:45:10+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/16727" target="_blank">BOJ 16727 ICPC</a>

<br>

### 💡 조건

1.  두 경기의 점수가 주어진다. 첫 경기는 페르세폴리스가 홈, 둘째 경기는 에스테글랄이 홈이다.

2.  **두 경기 합계 점수**가 높은 팀이 승리한다.

3.  합계가 같으면 **원정 경기에서 더 많이 득점한 팀**이 승리한다.

4.  그래도 같으면 `Penalty` 를 출력한다.

5.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
3 0
2 1
```

#### 실행결과 1

```py
Persepolis
```

#### 예제 2

```py
3 1
2 0
```

#### 실행결과 2

```py
Esteghlal
```

#### 예제 3

```py
2 0
2 0
```

#### 실행결과 3

```py
Penalty
```

<br>

### ⌨️ 문제 풀이

1.  먼저 두 팀의 **합계 점수**를 구해 비교한다.

    ```py
    p = p1+p2
    s = s1+s2
    ```

2.  합계가 다르면 많은 쪽이 승리다.

3.  합계가 같으면 **원정 득점**을 비교한다.
    페르세폴리스의 원정 득점은 둘째 경기의 `p2`, 에스테글랄의 원정 득점은 첫 경기의 `s1` 이다.

4.  제출한 코드는 `p1` 과 `s2` 를 비교하는데, 합계가 같을 때 `p1 + p2 = s1 + s2` 이므로
    `p1` 과 `s2` 의 대소는 `s1` 과 `p2` 의 대소와 반대가 된다. 그래서 큰 쪽이 **진 팀**이 된다.

    ```py
    elif p1 > s2:
        print("Esteghlal")
    ```

5.  두 값마저 같으면 승부차기이므로 `Penalty` 를 출력한다.

6.  변수 이름이 홈·원정에 따라 엇갈려 있어, 어느 값이 누구의 원정 득점인지 먼저 정리하는 것이 중요했다.

<br>

### 🖥 소스 코드

```py
p1, s1 = map(int, input().split())
s2, p2 = map(int, input().split())
p = p1+p2
s = s1+s2
if p == s:
    if p1 == s2:
        print("Penalty")
    elif p1 > s2:
        print("Esteghlal")        
    else:
        print("Persepolis")
elif p > s:
    print("Persepolis")
else:
    print("Esteghlal")
```

<br>

### 💾 느낀점

원정 다득점 규칙을 식으로 옮기는 과정에서 변수가 헷갈리기 쉬운 문제였다.
합계가 같다는 조건 덕분에 비교를 뒤집어 적어도 같은 결과가 나온다는 점이 재미있었다.
