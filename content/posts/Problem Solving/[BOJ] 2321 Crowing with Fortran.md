---
author: ["Jxun-h"]
title: "[BOJ] 2321 Crowing with Fortran"
date: "2026-12-15 17:20:15+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/2321" target="_blank">BOJ 2321 Crowing</a>

<br>

### 💡 조건

1.  입력이 **없다.**

2.  예제와 같이 수탉 모양의 아스키 아트를 출력한다.

3.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py

```

#### 실행결과 1

```py
,~
( 9> //)
 )(_///
( \_>/
 \__/
  ^^
```

<br>

### ⌨️ 문제 풀이

1.  입력이 없고 출력이 고정돼 있으므로 **그림을 그대로 출력**하면 끝난다.

2.  포트란으로 제출했다. `program ... end program` 사이에 출력문을 늘어놓는 구조다.

    ```text
    program print_ascii
        print "(a)", ",~"
    end program print_ascii
    ```

3.  포트란에서 `print *, ...` 처럼 **리스트 지시 출력**을 쓰면 줄 앞에 공백이 하나 붙는다.
    그러면 그림이 한 칸씩 밀려 틀리므로, `"(a)"` 형식을 지정해 **문자열을 그대로** 내보냈다.

4.  줄마다 `print` 를 하나씩 두어 예제와 같은 순서로 찍었다.

<br>

### 🖥 소스 코드

```text
program print_ascii
    print "(a)", ",~"
    print "(a)", "( 9> //)"
    print "(a)", " )(_///"
    print "(a)", "( \_>/"
    print "(a)", " \__/"
    print "(a)", "  ^^"
end program print_ascii
```

<br>

### 💾 느낀점

포트란을 쓸 일이 거의 없었는데, 출력 형식 하나로 앞 공백이 붙고 안 붙고가 갈린다는 걸 알게 됐다.
그림 문제는 결국 공백 한 칸 싸움이라 형식 지정이 곧 정답이었다.
