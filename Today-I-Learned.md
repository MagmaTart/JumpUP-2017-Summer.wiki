# 2017/07/26
버튼 입력 처리를 인터럽트로 하기 위하여, ATmega32U4에서의 인터럽트를 다시 정리해보았다.

일단 인터럽트 관련한 처리를 하기 위해서, __interrupt.h__ 헤더 파일을 인클루드해준다.
```
#include <avr/interrupt.h>
```
모든 외부 인터럽트의 처리를 가능하게 하기 위해서, __SREG__ 레지스터의 __I__ 비트를 1로 설정해주어야 한다. 이 작업은 다행히도 ```sei()```라는 함수가 처리해 준다.

이제 인터럽트를 설정해주어야 하는데, 두 가지의 레지스터가 사용된다. 바로 __EICRA, EICRB__와 __EIMSK__이다.
ATmega32U4의 데이터시트를 보면, 총 8개의 외부 인터럽트가 존재하는 것을 알 수 있다. __INT0__부터 __INT7__ 까지인데, __EICRA__는 __INT0, INT1, INT2, INT3__을 담당하고, __EICRB__는 __INT4, INT5, INT6, INT7__을 담당한다. 나는 4개의 버튼을 INT0~3을 이용해 처리할 것이므로, __EICRA__를 사용하기로 했다.

그리고 __EICRA__의 구성을 찾아보았다.
![EICRA](https://github.com/MagmaTart/JumpUP-2017-Summer/blob/master/mole-project/images/EICRA.PNG)

보다시피, __ISCn0, ISCn1__들의 묶음으로 이루어진 레지스터이다. 직감적으로 보아도 앞 숫자는 인터럽트 번호인 것 같다. 뒷 숫자까지 해서 각 비트의 의미를 설명해놓은 표를 찾았다.
![ISCn0_1](https://github.com/MagmaTart/JumpUP-2017-Summer/blob/master/mole-project/images/ISCn0_1.PNG)

예를 들어, __ISC31 == 1이고 ISC30 == 0__이면, INT3에서 하강에지 신호가 들어왔을 경우 인터럽트를 요청한다는 의미가 된다. 이 프로젝트에서는 버튼 입력을 하강에지 인터럽트로 처리할 것이므로, 0~3까지의 n에 대해서 __ISCn1 = 1, ISCn0 = 0__을 설정해주면 될 것이다.

이제 __EIMSK__ 레지스터를 이용하여 __INT3~INT0__의 인터럽트를 허용 설정해주어야 한다. __EIMSK__ 레지스터의 구조는 다음과 같다.
![EIMSK](https://github.com/MagmaTart/JumpUP-2017-Summer/blob/master/mole-project/images/EIMSK.PNG)

상위 4개의 비트인 __INT3, INT2, INT1, INT0__ 비트를 1로 설정해주면 인터럽트가 허용된다.

# 2017/07/25
```DDRD = 0xff```라는 코드는 어떻게 동작할까? 직접 알아보자.

먼저 ```<avr/io.h>``` 헤더 파일 내부를 보면, 다음과 같은 부분이 있다.

```
#elif define (__AVR_ATmega32U4__)
#  include <avr/iom32u4.h>
```

이 소스 코드가 실행되는 타겟 보드가 ATmega32U4이면, ```<avr/iom32U4.h>```을 include하라는 소리다. ```<avr/iom32U4.h>```의 내용을 보면, 다음과 같은 코드가 기술되어 있는 것을 볼 수 있다.

![iom32u4_inner](https://github.com/MagmaTart/JumpUP-2017-Summer/blob/master/mole-project/images/iom32u4_inner.PNG)

```
#define DDRD  _SFR_IO8(0x0A)
```

0x0A는 무슨 주소일까? Register Summary를 참고해 보자.

![ATmega32U4_datasheet_Register_Summary](https://github.com/MagmaTart/JumpUP-2017-Summer/blob/master/mole-project/images/ATmega32U4_datasheet_Register_Summary.PNG)

DDRD가 무엇인지는 알았다. __SFR_IO8__이라는 매크로 함수로 정의되어 있는데, 이는 어디서 찾을 수 있을까?

```<avr/io.h>```를 다시 살펴보면, 다음과 같은 부분이 있다.

![io_h_code_part](https://github.com/MagmaTart/JumpUP-2017-Summer/blob/master/mole-project/images/io_h_code_part.PNG)
```
#include <avr/sfr_defs.h>
```

그럼 ```<avr/sfr_defs.h>```를 살펴보자. 다음 부분에서 ```_SFR_IO8``` 매크로함수의 정의를 찾을 수 있었다.
![sfr_defs_h_part](https://github.com/MagmaTart/JumpUP-2017-Summer/blob/master/mole-project/images/sfr_defs_h_part.PNG)

다음과 같이 정의되어 있었다.

```#define _SFR_IO8(io_addr) _MMIO_BYTE((io_addr) + __SFR_OFFSET)```

이녀석 또한 다른 매크로 함수 __ _MMIO_BYTE __를 호출하고 있었다. 따라가서 찾아보니, 다음과 같은 정의를 확인할 수 있었다.

![sfr_defs_h_part2](https://github.com/MagmaTart/JumpUP-2017-Summer/blob/master/mole-project/images/sfr_defs_h_part2.PNG)

매크로 함수의 입력으로 넘어온 메모리의 주소를 unsigned 8비트 정수 포인터로 캐스팅해주고 있었다. 이제 ```__SFR_OFFSET```의 정의를 찾아보니 이랬다. 

![sfr_defs_h_part3](https://github.com/MagmaTart/JumpUP-2017-Summer/blob/master/mole-project/images/sfr_defs_h_part3.PNG)

인터넷을 찾아보니, 노멀 모드와 호환 모드의 여부에 따라 값이 달라지는 OFFSET 값이라고 하는데, 보통 0x20이 들어가는 것 같다.

위의 내용을 쭉 정리해보면, 아래의 문장들은 모두 같은 의미를 가진다는 것을 알 수 있다.

```
DDRD = 0xff;
_SFR_IO8(0x0A) = 0xff;
_MMIO_BYTE((0x0A) + __SFR_OFFSET) = 0xff;
_MMIO_BYTE((0x0A) + 0x20) = 0xff;
(*(volatile uint8_t *)((0x0A) + 0x20)) = 0xff;
(*(volatile uint8_t *)0x2A = 0xff;
```

자, 최종적으로 0x2A번지 레지스터에 0xff를 써 주고 있는 것을 볼 수 있다. 그럼 0x2A번지는 어떤 레지스터일까?

Register Summary를 참조해 보자.

![Wow](https://github.com/MagmaTart/JumpUP-2017-Summer/blob/master/mole-project/images/Wow.PNG)

정말 놀랍다!