chapter2
==============

02-1 c언어 복습
---------------
* 키워드 const
```c++
const int num = 10; //변수num 값을 상수로. 수정불가.
const int* ptr = &val; //포인터ptr을 이용해서 변수val의 값을 수정할 수 없음.
int* const ptr = &val; //포인터ptr값 자체를 수정할 수 없음.
const int* const ptr = &val; //포인터 ptr값 자체를 수정할 수 없고 그 값을 이용해서 val의 값을 수정할 수 없음.
```
* 프로그램 메모리 구조
1. 데이터 : 전역변수
2. 스택 : 지역변수, 함수 호출 시 매개변수
3. 힙 : 동적할당(malloc)

* call-by-value vs call-by-reference
call-by-value : 함수 호출 시 값만 매개변수로 복사한다.
call-by-reference : 함수 호출 시 주솟값을 매개변수로 사용한다. 주솟값에 의해 함수 외부공간에 선언된 변수에 접근할 수 있다.

02-2 자료형 bool
-----------------
false : 0   
true : 0을 제외한 모든 값

```c++
sizeof(true); 1Byte
sizeof(false); 1Byte
```

02-3 참조자(reference)
------------------
C++에서는 C에서 없는 참조자라는 문법이 존재한다.   
```c++
int *ptr = &num; //1
int &ref = num; //2
```
>  ptr은 num이라는 변수의 주소를 담은 포인터이다.   
>  참조자는 2번처럼 선언되며 선언과 동시에 변수를 할당해야 된다.   
>  변수 num에 접근하는 것과 참조자 ref에 접근하는 것은 사실강 같은 메모리 공간의 값을 사용한다는 의미이다.   
>  참조자는 기존에 있던 변수의 별칭 정도로 이해할 수 있다.
   
다음 예시는 포인터에 대한 참조자 선언의 예시이다.
```c++
int num = 12;
int *ptr = &num;
int **dptr = &ptr;

int &ref = num;
int *(&pref) = ptr;
int **(&dpref) = dptr;
```
기존의 포인터 선언에서 &기호만 추가되었다.   사용할 때에는 기존의 포인터와 이중포인터처럼 사용하면 된다.
   
02-4 참조자와 함수
-------------
참조자는 함수와 함께 사용할 때 사용자에게 편리함을 가져다준다.
다음 두가지 swap함수를 살펴보자
```c++
void swap1(int *num1, int *num2)
{
   int temp = *num1;
   *num1 = *num2;
   *num2 = temp;
}
int main(void)
{
   int val1 = 10;
   int val2 = 20;
   swap1(&val1,&val2);

   return 0;
}
```

```c++
void swap2(int &num1, int &num2)
{
   int temp = num1;
   num1 = num2;
   num2 = temp;
}
int main(void)
{
   int val1 = 10;
   int val2 = 20;
   swap2(val1,val2);

   return 0;
}
```
swap1은 주솟값을 이용한 call-by reference형태의 함수 호출이고   
swap2는 참조값을 이용한 call-by reference형태의 함수 호출이다.   
swap2함수가 호출될 때 참조값이 선언과 동시에 할당되기 때문에 문법적인 문제가 발생하지 않는다.   
   swap2함수를 사용하는 것이 주소연산에 대한 문법적인 부분을 덜어내기 때문에 가독성이 좋다고 생각될 수 있지만 다음과 같은 문제점이 발생한다.
```c++
int num = 24;
myFunc(num);
cout<<num<<enl;
```
myFunc의 인자로 변수가 선언되는지(call-by reference), 참조자가 선언되는지(call-by reference)에 따라서 num값이 그대로일 수도 있고 바뀔 수도 있는 문제점이 있다.   
결국 myFunc의 함수 원형을 살펴본 후 num값의 변화에 대해 직접 확인해보는 불편함이 존재한다.   
따라서 다음의 const키워드를 통해 명시적으로 값이 변경되지 않음을 표현해줄 수 있다.
```c++
void myFunc(const int &ref) { ... }
```
함수 호출 시에 참조값을 인자로 전달하지만 값 자체를 변경하지는 않겠다는 의미이다.   
> 그렇다면 그냥 call-by value로 값만 전달하면 될 것을 굳이 참조자를 쓰는 이유가 뭘까?
> 책에서는 실제로 참조자를 사용하지 않는 c++프로그래머들도 존재한다고 한다.
> 개인적인 생각으로 참조자가 좋은 건지 잘 모르겠지만 다른 사람의 코드를 볼 줄 알아야 하니 이런게 있는구나 하고 넘어가야겠다.