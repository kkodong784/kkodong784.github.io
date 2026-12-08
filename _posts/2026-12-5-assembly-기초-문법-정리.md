--- 
title: "[Assembly] 어셈블리어 기초 문법 정리"
categories: [Assembly]
tags: [Assembly]
toc: true
--- 
작성일자: 2026/12/5 ~ (작성중) <br>


(https://coding-factory.tistory.com/651 이 블로그 읽고 정리함)


## 개요 

### 어셈블리어란? 
어셈블리어는 대충 기계어와 명령어가 1:1로 대응되는 단어들로 구성되어 있는 저급언어이다. 
특징이라 한다면 저급 언어이기에 컴파일을 하더라도 간단한 명령으로 실행돼서 실행 속도가 굉장히 빠르다.

### 어셈블리 연산의 특징
메모리 주소 간의 연산을 수행할 때, 특정 주소에서 주소로 직접 연산을 할 수 없고, 반드시 레지스터를 거쳐간다. 

예를 들어 메모리 **0x24** 위치의 값을 **0x9A**에 옮기려면
우선 **0x24**에서 `rax`로 옮기고, `rax`에서 **0x9A**로 옮기는 식이다.

### 어셈블리 명령어 흐름 제어

어셈블리 코드 내의 모든 명령어는, 예를 들어
```asm
mov    rcx,qword ptr [rbp+60h]  
mov    qword ptr [rbp+30h],rcx  
lea    rcx,[rbp+20h]
```

이런 한 줄 한 줄의 명령어는 각자 `1byte` 이상 할당되어 메모리에 저장된다.
```
00007FF80FE20E2A  mov    rcx,qword ptr [rbp+60h]  
00007FF80FE20E2E  mov    qword ptr [rbp+30h],rcx  
00007FF80FE20E32  lea    rcx,[rbp+20h]
```
  

그리고 프로그램 카운터 역할을 수행하는 `EIP` 레지스터에
바로 다음에 수행될 명령어의 주소를 저장하고,
순차적 흐름에 따라 현재 명령어의 수행을 마칠 때마다
`EIP`에 저장된 주소를 증가시키게 된다. 

### WORD 

**WORD**는 CPU가 한 번에 처리할 수 있는 기본 데이터 처리 단위를 의미한다.
32비트 머신에서 **WORD**는 32비트, 64비트 머신에서는 64비트로 정의된다.
하드웨어적으로는 CPU의 기본 데이터 처리 단위와 일치하지만,  
소프트웨어에서 **WORD**는 16비트 타입을 의미한다. 


### 숫자 리터럴 

어셈블리 코드에 작성되는 숫자의 단위 : `byte` 

- **접미어**
    
    - `h` : 16진수 값 
    - `b` : 2진수 값 

(참고) 어셈브리에서 리터럴이란, 별로의 메모리 주소를 거치지 앟ㄴ고 명령어 기계어 코드 자체에 숫자를 직접 박아넣는 형태를 말함.
예를 들어서(x86),
`MOV EAX, 10` : (숫자 `10`이 리터럴이자 즉시값으로, 레지스터 EAX에 바로 들어갑니다.)

### 기본 문법

#### 단항 연산(Unary Operation) 

```text
<opcode> <operand>
```

#### 이항 연산(Binary Operation) 

- **Source** : `operand2`
- **Destination** : `operand1`
    
- `operand2`를 `operand1`에 `opcode` 한다.

```text
<opcode> <operand1>, <operand2>
```

#### 주석(Comment) 

```text
;<comment>
```

#### 레이블(Label) 

```text
<Label> : <opcode> <operand1> <operand2> ;<comment>
```

### 자료형 
#### BYTE 

- `8` bit (1byte) 

#### WORD 

- CPU의 기본 처리 단위 
- `16` bit (2byte) 

#### DWORD 

- Double Word
- `32` bit (4byte)

#### QWORD 

- Quadruple Word
- `64` bit (8byte)

#### 부호 있는 자료형

- SBYTE (8 bit)
- SWORD (16 bit)
- SDWORD (32 bit)
- SQWORD (64 bit)

## 본론 
### Intel 문법과 AT&T 문법 
어셈블리어에는 Intel문법과 AT&T 문법이 존재하며 또한 이들은 서로 호환되지 않습니다. 
서로의 문법에 대해 차이점이 존재하는데, 개발자들이 많이 사용하는 것은 Intel문법이다. (이 포스팅도 Intel 문법 기준으로 작성되었다.)

### 두 문법의 명령어 수행 방식

![[Pasted image 20261205233802.png|443]]

만약 위와 같은 명령어가 있다고 가정할 때 Intel Operand의 경우 Operand2가 Source고 Operand1이 Destination이 되며, **EBX의 값을 EAX에 더한다**라는 뜻이 되고 AT&T의 경우에는 반대가 되어 **EAX의 값을 EBX로 더한다**라는 뜻이 됩니다. 

간단하게 말하면 피 연산자가 서로 바뀐다는 것이다. 

> Opcode : 명령어   
> Operand : 피 연산자

### 숫자 표기 방식 
- Intel (숫자를 그대로 사용) 
	ex) 1, 2, 3, 4, 5 

- AT&T (앞에 $를 붙여서 사용) 
	ex) $1, $2, $3, $4, $5 

### 레지스터 표기 방식

- Intel (명칭 그대로 사용)
	ex) EAX, EBX, EBP

- AT&T (앞에 %를 붙임)
	ex) %EAX, %EBX, %EBP


### 어셈블리에서 사용되는 레지스터 종류
#### 범용 레지스터

![범용 레지스터|412](https://blog.kakaocdn.net/dna/JUiRe/btqTwX4wGwL/AAAAAAAAAAAAAAAAAAAAAP7hEEpPhowkmnxgRfPcWfEa0z2WXeK-57vsurTmNg0n/img.png?credential=yqXZFxpELC7KVnFOS48ylbz2pIh7yKj8&expires=1798729199&allow_ip=&allow_referer=&signature=hMO4%2FM4uwlJDrbWrqNuMwWBB47c%3D)

- **EAX :** 사칙연산 등 산술 연산에 자동으로 사용되며, 함수의 반환 값을 처리할 때도 사용됩니다.
- **EBX :** 간접 번지 지정에 사용됩니다. 산수, 변수를 저장합니다. 
	- (참고) 번지 데이터가 메모리(RAM)의 어디에 저장되어 있는지 알려주는 주소이다. 
- **ECX :** 반복(Loop)에서 반복 Count 역할을 수행합니다.
- **EDX :** EAX를 보조하는 역할을 합니다. 예를 들어 나누기를 진행할 경우 몫은 EAX에 나머지는 EDX에 저장됩니다. 
#### 인덱스 레지스터

![인덱스 레지스터|435](https://blog.kakaocdn.net/dna/bloszf/btqTtpNZRiR/AAAAAAAAAAAAAAAAAAAAANTSjncBXj1RkQnrjaaY63Bjo1EDl9DkuRo1f8PblEs8/img.png?credential=yqXZFxpELC7KVnFOS48ylbz2pIh7yKj8&expires=1798729199&allow_ip=&allow_referer=&signature=kMF2WTWqd1W98Uvp6A2yZNqNBf0%3D)

- **ESI :** 복사나 비교를 할 경우 출발지 주소를 저장하는 레지스터입니다.
- **EDI :** 복사나 비교를 할 경우 목적지 주소를 저장하는 레지스터입니다.
#### 포인터 레지스터

![포인터 레지스터|438](https://blog.kakaocdn.net/dna/cYVSuw/btqTvQEvc1O/AAAAAAAAAAAAAAAAAAAAABjumsbaXTDYpkkXx7I0yHQfDVBh42SGqqk9_gFgIHTd/img.png?credential=yqXZFxpELC7KVnFOS48ylbz2pIh7yKj8&expires=1798729199&allow_ip=&allow_referer=&signature=LXnuQuIh5d2SgwI1R8PRJq3DfMA%3D)

- **EIP :** 다음에 실행할 명령어의 주소를 가지고 있는 레지스터입니다. 현재 실행하고 있는 명령어가 종료되면 이 레지스터에 있는 명령어를 실행하게 됩니다.
- **ESP :** Stack Pointer의 가장 최근에 저장된 공간의 주소를 저장하는 레지스터입니다.
- **EBP :** Stack Pointer의 기준점(바닥 부분)을 저장하는 레지스터입니다. 

(솔직히 말해서 일단 참고한 블로그에 있는 내용을 적긴했는데 아직까지 정확히 뭔지는 모르겠다.)


### 어셈블리어 기본 명령어 정리
(따로 정리할까 생각이 들었는데, 이 표 형식이 가장 이해가 잘 되는거 같다.)

| 명령어      | 예제              | 설명                            | 분류     |
| :------- | :-------------- | :---------------------------- | :----- |
| **push** | `push eax`      | `eax`의 값을 스택에 저장              | 스택 조작  |
| **pop**  | `pop eax`       | 스택 가장 상위에 있는 값을 꺼내서 `eax`에 저장 | 스택 조작  |
| **mov**  | `mov eax, ebx`  | 메모리나 레지스터의 값을 옮길 때 사용         | 데이터 이동 |
| **lea**  | `LEA  EDX, EBP` | 메모리의 주소값을 저장할 때 사용            | 데이터 이동 |
| **inc**  | `inc eax`       | `eax`의 값을 1 증가시킴 (`++`)       | 데이터 조작 |
| **dec**  | `dec eax`       | `eax`의 값을 1 감소시킴 (`--`)       | 데이터 조작 |
| **add**  | `add eax, ebx`  | 레지스터나 메모리의 값을 덧셈할 때 사용        | 논리, 연산 |
| **sub**  | `sub eax, ebx`  | 레지스터나 메모리의 값을 뺄셈할 때 사용        | 논리, 연산 |
| **call** | `call proc`     | 프로시저(함수)를 호출                  | 프로시저   |
| **ret**  | `ret`           | 호출했던 바로 다음 지점으로 복귀            | 프로시저   |
| **cmp**  | `cmp eax, ebx`  | 레지스터와 레지스터의 값을 비교             | 비교     |
| **jmp**  | `jmp proc`      | 특정한 곳으로 분기(이동)                | 분기     |
| **int**  | `int $0x80`     | OS에 할당된 인터럽트 영역을 통해 시스템 콜 호출  | 인터럽트   |
| **nop**  | `nop`           | 아무 동작도 하지 않음 (No Operation)   | 기타     |

그리고 위에서 보이다싶이, 어셈블리 명령어를 공부하다보면 계속 만나는 '스택' 이라는 용어 또한 알아보자. 
### '스택' 이란? 

#### 의미
메모리(RAM)의 한 영역 이다. 
자료구조에서 배운 스택의 특징처럼, 데이터를 (임시로) 스택 구조로 쌓아두고 사용하는 메모리 구역이다. 
이때, RAM의 일부이기 때문에, 스택의 모든 칸에도 번지(메모리 주소)가 붙어 있다. 

#### 레지스터와 스택과 관련성
스택이라는 공간 자체는 RAM에 있지만, 지금 스택의 어디 주소에 있는 데이터가 있는지를 기억하고 다루기 위해 
전용 레지스터를 사용한다. 

#### 메모리와 레지스터의 차이
메모리와 레지스터의 차이에 대해서 간단하게 설명해보자면, 
#####  1. 레지스터 (Register)
- **위치:** CPU **내부**에 있음.
- **특징
	1. 개수가 아주 적기 때문에 번호(번지)를 붙일 필요 없이 **각각 고유한 '이름(ex. ESP 등)'으로 직접 부른다. 
	2. 처리속도: 가장 빠름 
	3. 저장용량: 매우 작음
	
#####  2. 메모리 (RAM)
- **위치:** CPU **외부**에 꽃혀있음.
- **특징
	1. 8GB, 16GB처럼 수십억 개의 데이터 칸이 빽빽하게 모여 있다. 개수가 너무 많아서 일일이 이름을 지어줄 수 없으므로, **1번지, 2번지, 3번지... 식으로 '주소(번지)'를 매겨서 관리**한다. 
	2. 처리속도: 레지스터보다 **느림** (데이터 이동 통로 필요하기 때문)
	3. 저장용량: 매우 큼



### 어셈블리어 코드 실제로 읽어보기

```c
#include<stdio.h>

int main() {
    int a = 1;
    int b = 2;	
    int c = a + b;
    
    printf("%d", c);
}

```

```asm
 push        ebp  
 mov         ebp,esp  
 sub         esp,0E4h  
 push        ebx  
 push        esi  
 push        edi  
 lea         edi,[ebp+FFFFFF1Ch]  
 mov         ecx,39h  
 mov         eax,0CCCCCCCCh  
 rep stos    dword ptr es:[edi]  
 mov         ecx,9AC003h  
 call        009A1316  
 mov         dword ptr [ebp-8],1  
 mov         dword ptr [ebp-14h],2  
 mov         eax,dword ptr [ebp-8]  
 add         eax,dword ptr [ebp-14h]  
 mov         dword ptr [ebp-20h],eax  
 mov         eax,dword ptr [ebp-20h]  
 push        eax  
 push        9A7D08h  
 call        009A10CD  
 add         esp,8  
 xor         eax,eax  
 pop         edi  
 pop         esi  
 pop         ebx  
 add         esp,0E4h  
 cmp         ebp,esp  
 call        009A123F  
 mov         esp,ebp  
 pop         ebp  
 ret  

```

해석하면 다음과 같다.
(작성중)

### 참조
1. https://rito15.github.io/posts/intel-assembly-memo/
2. https://coding-factory.tistory.com/651
