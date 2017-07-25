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