---
author: ["Jxun-h"]
title: "[BOJ] 2387 Howl with Algol 68"
date: "2026-12-15 17:20:30+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/2387" target="_blank">BOJ 2387 Howl</a>

<br>

### 💡 조건

1.  입력이 **없다.**

2.  예제와 같이 달을 보고 우는 늑대 모양을 출력한다.

3.  어느 줄도 **공백으로 끝나면 안 된다.** 늑대의 눈은 백틱(`` ` ``) 문자다.

4.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py

```

#### 실행결과 1

```py
                     .
                    / V\
                  / `  /
                 <<   |
                 /    |
               /      |
             /        |
           /    \  \ /
          (      ) | |
  ________|   _/_  | |
<__________\______)\__)
```

<br>

### ⌨️ 문제 풀이

1.  출력이 고정이므로 **그림을 줄 단위로 그대로** 내보내면 된다.

2.  알골 68로 제출했다. `print` 가 출력할 것들의 묶음을 받고,
    그 안의 `newline` 이 줄바꿈 역할을 한다.

    ```text
    print(("                     .",newline));
    print(("                    / V\",newline));
    ```

3.  그래서 괄호가 두 겹이다. 바깥은 `print` 호출, 안쪽은 **문자열과 `newline` 의 묶음**이다.

4.  줄마다 세미콜론으로 끊고 **마지막 줄에는 세미콜론을 붙이지 않았다.**

5.  눈 자리에 들어가는 백틱은 물결(`~`)과 같은 키에 있는 문자로,
    작은따옴표로 바꿔 쓰면 틀린 출력이 된다.

<br>

### 🖥 소스 코드

```text
 print(("                     .",newline));
  print(("                    / V\",newline));
  print(("                  / `  /",newline));
  print(("                 <<   |",newline));
  print(("                 /    |",newline));
  print(("               /      |",newline));
  print(("             /        |",newline));
  print(("           /    \  \ /",newline));
  print(("          (      ) | |",newline));
  print(("  ________|   _/_  | |",newline));
  print(("<__________\______)\__)",newline))
```

<br>

### 💾 느낀점

알골 68은 이름만 들어 봤던 언어인데, 출력 묶음에 `newline` 을 같이 넣는 방식이 낯설면서 재미있었다.
그림 문제 덕분에 평소 써 볼 일 없는 언어의 출력문을 하나씩 익히게 된다.
