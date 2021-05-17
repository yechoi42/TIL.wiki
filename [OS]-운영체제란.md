> Operating System Concepts Chapter 1.1 ~ 1.

### computer란?
- 정보를 처리하는 기계

### 정보란?
- 불확실성을 측정한 양적인 표현
- 정보의 최소 단위는 bit(binary digit)

### 컴퓨터가 정보를 처리하는 방식
- 덧셈: 가산기
- 뺄셈: 2의 보수 표현법
- 곱셈, 나눗셈: 덧셈과 뺄셈의 반복
- 실수 연산: 부동 소수점 표현법
- 함수: GOTO

### 컴퓨터의 특징
1. 범용성(universality)
- [NAND 게이트](https://m.blog.naver.com/tb_elec_engineer/221010474579)만으로 모든 계산을 할 수 있다
- 범용 컴퓨터: general-purpose computer
2. 계산가능성(computability)
- turing-computable: 튜링머신으로 계산 가능한 것
- halting problem(정지 문제): 튜링머신으로 풀 수 없는 문제

### 앨런 튜링
- 컴퓨터의 할아버지
- 그 당시 제안 개념: Head, Tape, Turing Machines, Universal Turing Machines
- 현대 컴퓨터 구조: CPU, RAM, application programs, operating systems

### 폰노이만
- 컴퓨터의 아버지
- 내장형 프로그램 방식(Stored-Program Concept)을 처음으로 도입: 메모리(RAM)에 프로그램을 저장하는 컴퓨터
- program is a set of instructions that tells a computer's hardware to perform a task.
- 폰노이만 구조(ISA, Instruction Set Archtecture): RAM의 프로그램 명령어를 fetch해 CPU에서 execute

### operation system
- is a program running at all times on the computer
- to provide system services to application programs
- to manage processes, resources, user interfaces and so on. 
- a software that operates a computer system
- 컴퓨터에서 항상 실행되는 프로그램
- 어플리케이션 프로그램에 시스템 서비스를 제공
- 프로세스, 리소스, 유저 인터페이스 등을 관리
- 컴퓨터 시스템을 운영하는 소프트웨어