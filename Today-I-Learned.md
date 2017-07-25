# 2017/07/25
```DDRD = 0xff```라는 코드는 어떻게 동작할까? 직접 알아보자.

먼저 ```<avr/io.h>``` 헤더 파일 내부를 보면, 다음과 같은 부분이 있다.

```
#elif define (__AVR_ATmega32U4__)
#  include <avr/iom32u4.h>
```

이 소스 코드가 실행되는 타겟 보드가 ATmega32U4이면, ```<avr/iom32U4.h>```을 include하라는 소리다. ```<avr/iom32U4.h>```의 내용을 보면, 다음과 같은 코드가 기술되어 있는 것을 볼 수 있다.
//코드 사진
```
#define DDRD  _SFR_IO8(0x11)
```

DDRD가 무엇인지는 알았다. __SFR_IO8__이라는 매크로 함수로 정의되어 있는데, 이는 어디서 찾을 수 있을까?

__<avr/io.h>__를 다시 살펴보면, 다음과 같은 부분이 있다.
//코드 사진
```
#include <avr/sfr_defs.h>
```

그럼 __<avr/sfr_defs.h>__를 살펴보자. 다음 부분에서 __SFR_IO8__ 매크로함수의 정의를 찾을 수 있었다.
//사진

다음과 같이 정의되어 있었다.
```#define _SFR_IO8(io_addr) _MMIO_BYTE((io_addr) + __SFR_OFFSET)```

이녀석 또한 다른 매크로 함수 __ _MMIO_BYTE __를 호출하고 있었다. 따라가서 찾아보니, 다음과 같은 정의를 확인할 수 있었다.

//사진

__ __SFT