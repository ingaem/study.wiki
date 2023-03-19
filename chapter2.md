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

