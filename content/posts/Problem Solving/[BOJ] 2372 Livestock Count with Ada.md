---
author: ["Jxun-h"]
title: "[BOJ] 2372 Livestock Count with Ada"
date: "2026-12-15 17:20:20+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/2372" target="_blank">BOJ 2372 Livestock Count</a>

<br>

### 💡 조건

1.  입력이 **없다.**

2.  가축의 종류와 마릿수를 예제와 같은 표 모양으로 출력한다.

3.  구분선은 밑줄이 아니라 **빼기 기호(`-`)** 다.

4.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py

```

#### 실행결과 1

```py
Animal      Count
-----------------
Chickens      100
Clydesdales     5
Cows           40
Goats          22
Steers          2
```

<br>

### ⌨️ 문제 풀이

1.  출력이 고정이므로 **예제를 그대로 옮겨 적으면** 된다.

2.  에이다로 제출했다. `with Ada.Text_IO; use Ada.Text_IO;` 로 출력 패키지를 가져오고
    `Put_Line` 로 한 줄씩 찍는 구조다.

    ```text
    with Ada.Text_IO; use Ada.Text_IO;

    procedure Main is
    begin
      Put_Line ("Animal      Count");
    end Main;
    ```

3.  표의 열이 맞아 보이는 것은 **문자열 안의 공백 개수** 덕분이다.
    자리맞춤 기능을 쓰지 않고 예제의 공백을 그대로 세어 넣었다.

4.  구분선은 `-` 17개다. 밑줄(`_`)로 쓰면 틀리므로 문제에서 따로 짚어 준 부분이다.

<br>

### 🖥 소스 코드

```text
with Ada.Text_IO; use Ada.Text_IO;

procedure Main is
begin
  Put_Line ("Animal      Count");
  Put_Line ("-----------------");
  Put_Line ("Chickens      100");
  Put_Line ("Clydesdales     5");
  Put_Line ("Cows           40");
  Put_Line ("Goats          22");
  Put_Line ("Steers          2");	
end Main;
```

<br>

### 💾 느낀점

에이다는 문법이 길어 보이지만 출력만 하는 문제에서는 `Put_Line` 만 알면 됐다.
표를 맞추는 일이 서식 기능이 아니라 공백 세기였다는 게 이런 문제의 전부였다.
