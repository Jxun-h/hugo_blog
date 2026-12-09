---
author: ["Jxun-h"]
title: "[BOJ] 25206 너의 평점은 with Python"
date: "2026-12-09 10:47:10+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "문자열", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/25206" target="_blank">BOJ 25206 너의 평점은</a>

<br>

### 💡 조건

1.  과목명, 학점, 등급이 공백으로 구분되어 **20줄** 주어진다.

2.  **전공평점**은 (학점 × 과목평점)의 합을 학점의 총합으로 나눈 값이다.

3.  과목평점은 A+ 4.5, A0 4.0, B+ 3.5, B0 3.0, C+ 2.5, C0 2.0, D+ 1.5, D0 1.0, F 0.0 이다.

4.  등급이 **`P` 인 과목은 계산에서 제외**한다.

5.  절대오차 또는 상대오차가 10의 -4제곱 이하이면 정답이다.

6.  **문자열 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
ObjectOrientedProgramming1 3.0 A+
IntroductiontoComputerEngineering 3.0 A+
ObjectOrientedProgramming2 3.0 A0
CreativeComputerEngineeringDesign 3.0 A+
AssemblyLanguage 3.0 A+
InternetProgramming 3.0 B0
ApplicationProgramminginJava 3.0 A0
SystemProgramming 3.0 B0
OperatingSystem 3.0 B0
WirelessCommunicationsandNetworking 3.0 C+
LogicCircuits 3.0 B0
DataStructure 4.0 A+
MicroprocessorApplication 3.0 B+
EmbeddedSoftware 3.0 C0
ComputerSecurity 3.0 D+
Database 3.0 C+
Algorithm 3.0 B0
CapstoneDesigninCSE 3.0 B+
CompilerDesign 3.0 D0
ProblemSolving 4.0 P
```

#### 실행결과 1

```py
3.284483
```

#### 예제 2

```py
BruteForce 3.0 F
Greedy 1.0 F
DivideandConquer 2.0 F
DynamicProgramming 3.0 F
DepthFirstSearch 4.0 F
BreadthFirstSearch 3.0 F
ShortestPath 4.0 F
DisjointSet 2.0 F
MinimumSpanningTree 2.0 F
TopologicalSorting 1.0 F
LeastCommonAncestor 2.0 F
SegmentTree 4.0 F
EulerTourTechnique 3.0 F
StronglyConnectedComponent 2.0 F
BipartiteMatching 2.0 F
MaximumFlowProblem 3.0 F
SuffixArray 1.0 F
HeavyLightDecomposition 4.0 F
CentroidDecomposition 3.0 F
SplayTree 1.0 F
```

#### 실행결과 2

```py
0.000000
```

<br>

### ⌨️ 문제 풀이

1.  등급과 평점의 대응은 **사전**으로 적어 둔다.
    `P` 는 넣지 않고 따로 걸러 낸다.

2.  줄 수가 20으로 정해져 있으므로 그만큼만 반복한다.
    한 줄을 `split()` 하면 과목명·학점·등급 세 조각이 나온다.

    ```py
    course, pt, grade = stdin.readline().split()
    ```

3.  학점은 소수점이 붙을 수 있어 `float` 로 바꾼다.

4.  등급이 `P` 면 **아무 것도 더하지 않고** 넘어간다.
    분자뿐 아니라 **분모에서도 빠져야** 하므로 학점 합에도 더하지 않는 것이 중요하다.

    ```py
    if grade == 'P':
        pass
    else:
        sum_pt += pt
        sum_var += pt * grade_pt
    ```

5.  마지막에 두 합을 나누고 소수점 여섯 자리까지 출력한다.

    ```py
    print("%.6f" % round(sum_var / sum_pt, 6))
    ```

6.  허용 오차가 있는 문제라 자릿수를 넉넉히 내보내면 된다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

d = {
    'A+': 4.5,
    'A0': 4.0,
    'B+': 3.5,
    'B0': 3.0,
    'C+': 2.5,
    'C0': 2.0,
    'D+': 1.5,
    'D0': 1.0,
    'F': 0.0
}

sum_var = 0.0
sum_pt = 0.0

for _ in range(20):
    course, pt, grade = stdin.readline().split()
    pt = float(pt)
    grade_pt = None

    if grade == 'P':
        pass
    else:
        sum_pt += pt
        grade_pt = d[grade]
        sum_var += pt * grade_pt

print("%.6f" % round(sum_var / sum_pt, 6))
```

<br>

### 💾 느낀점

계산 자체는 가중평균이라 간단했고, 실제로 신경 쓸 곳은 `P` 과목을 **분모에서도 빼야 한다**는 한 줄이었다.
제외 조건이 나오면 분자와 분모 양쪽을 모두 확인하는 습관이 필요하다고 느꼈다.
