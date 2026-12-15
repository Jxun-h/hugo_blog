---
author: ["Jxun-h"]
title: "[BOJ] 9654 나부 함대 데이터 with Python"
date: "2026-12-15 18:55:25+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/9654" target="_blank">BOJ 9654 나부 함대 데이터</a>

<br>

### 💡 조건

1.  입력이 **없다.**

2.  나부 행성 함대 정보를 **표 형태**로 출력한다.

3.  처음 두 열의 너비는 **15자**, 세 번째 열은 **11자**, 마지막 열은 **10자**다.

4.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py

```

#### 실행결과 1

```py
SHIP NAME      CLASS          DEPLOYMENT IN SERVICE
N2 Bomber      Heavy Fighter  Limited    21        
J-Type 327     Light Combat   Unlimited  1         
NX Cruiser     Medium Fighter Limited    18        
N1 Starfighter Medium Fighter Unlimited  25        
Royal Cruiser  Light Combat   Limited    4         
```

<br>

### ⌨️ 문제 풀이

1.  출력이 고정이므로 표를 **그대로 옮겨 적으면** 된다.

2.  열 너비가 정해져 있어 각 칸 뒤에 **공백을 채워** 자리를 맞췄다.
    마지막 열도 10자를 채워야 해서 줄 끝에 공백이 남는다.

3.  `ljust` 나 형식 지정(`{:<15}`)으로 자리를 맞출 수도 있지만,
    고정된 표라면 공백을 그대로 넣는 쪽이 눈으로 확인하기 쉽다.

4.  삼중 따옴표 안에 표를 통째로 넣어 `print` 한 번으로 끝냈다.

5.  줄 끝 공백이 그대로 들어가야 하므로, 편집기에서 **줄 끝 공백을 자동으로 지우는 설정**이 켜져 있으면 틀린다.

<br>

### 🖥 소스 코드

```py
print('''SHIP NAME      CLASS          DEPLOYMENT IN SERVICE
N2 Bomber      Heavy Fighter  Limited    21        
J-Type 327     Light Combat   Unlimited  1         
NX Cruiser     Medium Fighter Limited    18        
N1 Starfighter Medium Fighter Unlimited  25        
Royal Cruiser  Light Combat   Limited    4         ''')
```

<br>

### 💾 느낀점

줄 끝 공백이 답의 일부인 보기 드문 문제라, 편집기 설정까지 신경 써야 했다.
표 형식을 맞추는 문제는 보통 형식 지정자를 쓰지만, 내용이 고정이면 그대로 붙여 넣는 것이 가장 정확했다.
