---
author: ["Jxun-h"]
title: "[BOJ] 5704 팬그램 with Java"
date: "2026-12-09 10:17:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "문자열", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/5704" target="_blank">BOJ 5704 팬그램</a>

<br>

### 💡 조건

1.  **팬그램**은 알파벳 26글자를 모두 사용한 문장이다.

2.  문장이 주어지면 팬그램이면 `Y`, 아니면 `N` 을 출력한다.

3.  각 문장은 200글자 이하이고 소문자와 공백으로 이루어진다.

4.  입력의 마지막 줄에는 **별표(`*`)** 하나가 주어진다.

5.  **문자열 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
jackdawf loves my big quartz sphinx
abcdefghijklmnopqrstuvwxyz
hello world
*
```

#### 실행결과 1

```py
Y
Y
N
```

<br>

### ⌨️ 문제 풀이

1.  26글자가 전부 나왔는지만 보면 되므로 **글자마다 세어 두는 배열** 하나면 된다.

    ```java
    int[] arr = new int[26];
    ```

2.  문자를 인덱스로 바꿀 때는 소문자 `a` 의 코드 값인 97을 뺀다.

    ```java
    int idx = str.charAt(i) - 97;
    if(idx > -1) arr[idx] += 1;
    ```

3.  공백은 코드 값이 97보다 작아 음수가 나온다.
    그래서 `idx > -1` 로 걸러 내면 공백을 따로 비교할 필요가 없다.

4.  다 세고 나서 **0인 칸이 하나라도 있으면** 팬그램이 아니다.
    찾는 즉시 `flag` 를 내리고 반복을 멈춘다.

5.  줄 수가 정해져 있지 않으므로 `while(true)` 로 읽다가 별표를 만나면 빠져나온다.

    ```java
    if (Objects.equals(str, "*")) break;
    ```

6.  문장에 공백이 포함되므로 단어 단위가 아니라 **줄 단위**로 읽어야 한다.

<br>

### 🖥 소스 코드

```java
import java.util.Objects;
import java.util.Scanner;

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        while(true){
            int[] arr = new int[26];
            String str = sc.nextLine();
            if (Objects.equals(str, "*")) break;

            for(int i=0; i<str.length(); i++){
               int idx = str.charAt(i) - 97;
               if(idx > -1) arr[idx] += 1;
            }

            boolean flag = true;
            for(int i=0; i<26; i++){
                if(arr[i] == 0) {
                    flag = false;
                    break;
                }
            }

            if(flag) System.out.println("Y");
            else System.out.println("N");
        }
    }
}
```

<br>

### 💾 느낀점

26칸짜리 배열 하나로 끝나는 문제라, 실제로 고민한 곳은 공백을 어떻게 걸러 내느냐였다.
코드 값으로 바꾼 뒤 음수를 버리는 방식이 비교 조건을 하나로 줄여 줬다.
