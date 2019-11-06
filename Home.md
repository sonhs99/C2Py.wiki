# 서론
본 위키는 컴파일러(인터프리터)를 제작하는 데 있어 어휘, 구문, 의미 분석을 하는 방법을 추적하는 문서이다.

만약 개별적인 구현을 보기 원한다면 각각의 경우에 해당하는 문서를 참고하라.

이 문서는 개괄적인 문법을 정의한다.

# 0. 식별자, 수
식별자는 첫 문자가 알파벳 대소문자로 시작하여 대소문자, 숫자를 포함한 문자열이다.

다만, 키워드는 식별자가 될 수 없다.

* 예) a(O), b5(O), 5d(X), int(X), ThisSentenseIsFalse(O), The#Code(X)

수는 숫자를 나열한 문자열이다. 0을 제외한 다른 정수는 0이 가장 앞에 올 수 없다.

* 예) 0(O), 1(O) 123456789(O), 01(X)

실수는 중간에 점(.)을 이용하여 표현한다. 실수 또한 0이 가장 뒤에 올 수 없다.

* 예) 0.1(O), 0.12345(O), 0.0(X)

# 1. 변수
변수의 타입은 정수형, 실수형, 배열로 나뉜다. 변수 선언 형식은 다음과 같다.

> <type\> <indentifier\> [ = <expr\> ]

정수형과 실수형은 각각 int와 float으로 선언한다.

* 예) int a, float b

배열은 기본 형(int, float) 옆에 배열의 크기를 명시하여 선언한다.

* 예) int[4] arr, float[5] arr2

기본 타입의 변수는 선언과 동시에 초기화 될 수 있다.

* 예) int a = 5, float b = 4/5

같은 타입을 쉼표(,)를 이용하여 동시에 선언할 수 있다. (다만 초기화 식이 실행되는 순서는 보장할 수 없다.)

* 예) int a = 5, b : a(int), b(int)
* 예) float[4] arr, arr2 : arr(float[]), arr2(float[])

# 2. 식, 연산자 우선순위
식은 연산자와 식별자, 수로 이루어진 문자열이다. 연산자 우선순위에 관한 것은 어휘 분석 문서를 참조한다.

# 3. 조건문
조건문은 if-elif-else문으로 구성된다. 조건문의 구조는 다음과 같다.

> if <cond\> : <block\> [elif <cond\> : <block\>]\* [else : <block\>]

예시는 다음과 같다.

    if a == 5 : return 1;
    elif a == 6 : return 2;
    else : return 0;

<cond\>에는 평가 가능한 식이 올 수 있다.

# 4. 반복문
반복문은 while 반복문과 for 반복문이 있다.
## 4-1. while 반복문
가장 기본적인 반복문으로 while 반복문의 구조는 다음과 같다.

> while <cond\> : <block\> [else : <block\>]

예시는 다음과 같다.

    while a != 5 : a = a+1;
    else : print(a);

<cond\>에는 평가 가능한 식이 올 수 있다.

else 문은 while문을 break문으로 빠저나가지 않고 정상적으로 종료했을 때 실행된다.

## 4-2. for 반복문
반복 가능한 객체를 순회할 때 사용하는 반복문이다. for 반복문의 구조는 다음과 같다.

> for <expr\> in <expr\> : <block\> [else : <block\>]

예시는 다음과 같다.

    for a in arr : b = b + a;
    else : print(b);

첫 번째 식에서는 for에서 쓸 변수를, 두번째 식에서는 순회할 객체를 넣는다.

else문은 모든 객체를 도중 중단 없이 순회했을 때 실행된다.

## 4-3 break 문, continue 문
break 문과 continue 문의 구조는 다음과 같다.

> break

> continue

break 문은 가장 바깥쪽 반복문을 빠저나오는 역할을 하고, continue 문은 다음 반복으로 넘어가는 역할을 한다.

break 문을 사용하여 반복문을 빠저나왔을 때, 반복문에 연결된 else 문은 실행되지 않는다.

# 5. 블록, 함수
블록의 구조는 다음과 같으며, 블록을 사용하는 식이 존재할 경우 블록 안의 식은 사용하는 바깥쪽 식에 종속된다.

블록의 구조는 다음과 같다.

> begin <decls\> <stmts\> end

즉, 선언이 다른 문장 앞에 존재한다. 예시는 다음과 같다.

    begin
         int a;
         func(a);
    end

함수의 구조는 다음과 같다.

> function <identifier\> [ (<ident_list\> : <type\> ;)* ] : <type\> <block\>

예시는 다음과 같다.

    function func (a, b : int;) : int 
    begin
         int c = 0;
         c = a + b;
         return c;
    end

return 문은 함수의 값을 반환하기 위한 문장으로 구조는 다음과 같다.

> return [<expr\>]

## 6. 그 외 문장
nop 문장의 구조는 다음과 같다.

> nop

nop 문은 말 그대로 아무런 일을 하지 않는다. 

# 결론 : 전체적인 코드 구조
전체적인 코드의 구조는 다음과 같다.

> mainprog <identifier\> ; [<decls\>] <defuncs\>

mainprog는 코드에서 가장 먼저 실행될 함수를 지정한다. (Entry Point)

<decls\>는 전역에서 선언된 변수들을 가리킨다.

<defuncs\>는 함수를 정의하는 부분으로, mainprog 때문에 하나 이상의 함수가 정의되야 한다.

예시는 다음과 같다.

    mainprog main;
    int a;
    function func : int
    begin
         float c = 5;
         a = c / 5;
         return a;
    end

