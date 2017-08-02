# 2017/08/01
### USART 시리얼 통신에서의 동기와 비동기

동기와 비동기의 뜻부터 알아보자. 동기는 한자어 그대로 시간이 같다는 의미이고, 비동기는 그렇지 않다는 의미이다. 일반적으로 두 장치가 동기되었다는 말의 뜻은, 두 장치가 맞추어 동작하는 타이밍이 일치한다는 의미이다.

기계에서, 장치의 타이밍은 곧 시간을 의미한다. 그리고 기계의 시간은, 클럭으로 계산한다. 그러므로 동기 통신을 하려면 클럭을 통한 무언가가 필요할 것이다. 

USART 통신을 동기 방식으로 진행한다면, 송신자와 수신자는 같은 클럭을 공유하게 된다. 그리고 그 클럭 신호에 맞추어, 데이터를 전송하고 수신하게 된다. 두 장치의 송신 수신 속도가 동일하므로 더 단순하게 데이터를 전송할 수 있다.


# 2017/07/31
### 함수가 실행되는 과정
함수가 실행되는 과정을, 실제 디바이스 드라이버 단까지 자세하게 살펴보았다.

C언어에서 어떤 함수를 호출하면, 아니 C언어가 아니라 어떤 언어로 작성된 프로그램이라도, 결국은 하드웨어를 컨트롤해야 한다. User Application은 하드웨어를 직접 컨트롤할 수 없기 때문에, Kernel에 System Call을 보내야 한다. User Level에서 호출한 함수는 당연히 바로 하드웨어를 건들 수 없다. 그래서 그 함수의 내용을 까 보면, 결국에는 시스템 함수를 호출하는 모양으로 동작하는 것을 알 수 있다.

### 소프트웨어 인터럽트와 하드웨어 인터럽트
소프트웨어 인터럽트와 하드웨어 인터럽트에 관해서도 정리했다. 단무(지) 스럽게 설명하자면, 하드웨어 인터럽트는 CPU 외부 하드웨어의 변화로 발생하는 인터럽트이고, 소프트웨어 인터럽트는 CPU가 프로그램을 실행하면서 요청에 의해 발생하는 인터럽트이다. 여기서 요청은 타이머 등에 의한 정상적인 요청이든 에러에 의한 돌발적인 요청이든 상관없다.

하드웨어 인터럽트는 Low-Level, Rising edge, Falling edge 세 가지의 동작 방식이 있다. Low-Level은 인터럽트 신호가 LOW를 유지할 때 계속 서비스되는 인터럽트이다. 보통 센서를 다룰 때 사용된다. Rising edge와 Falling edge는 각각 LOW -> HIGH, HIGH -> LOW로 인터럽트 신호가 변화하는 순간에 발동되는 인터럽트로, 버튼 입력에 의한 인터럽트가 대표적이다.

# 2017/07/28
```sei()``` 함수와 ```cli()``` 함수는 ATmega32U4의 CPU 명령어였다.

프로그램에서 무한 루프를 시작하기 전 초기화 과정의 시작과 끝에 각각 ```cli()```와 ```sei()``` 함수를 호출해주는 것이 좋다. 마치 부팅 시 커널 보호를 위해 외부 장치를 막아놓은 것과 같은 것이다.

# 2017/07/27
*Disk에서 Memory로 프로그램이 적재될 때, 함수와 전역변수의 Symbol들만 남는다.

이들은 리눅스에서 간단히 확인 가능하다. 리눅스의 root 디렉터리 밑에는 proc이라는 디렉터리가 있다.

![proc_ls](https://github.com/MagmaTart/JumpUP-2017-Summer/blob/master/mole-project/images/proc_ls.PNG)

이 디렉터리의 하위 파일들과 디렉터리들은 __실제 파일이 아니다.__ 이 디렉터리는 커널의 일부를 보여주기 위한 가상의 디렉터리이다. 이 디렉터리의 파일들은 모두 현재 리눅스의 메모리 상에 있는 내용을 가상으로 파일화 시켜놓은 것들이다. 숫자 이름의 하위 디렉터리들이 많이 보이는데, 이것들은 모두 현재 동작중인 프로세스들의 PID이다.

하위 파일 kallsyms에는, 메모리 내의 모든 Symbol들의 정보가 담겨 있다.

![kallsyms](https://github.com/MagmaTart/JumpUP-2017-Summer/blob/master/mole-project/images/kallsyms.PNG)

현재 메모리의 모든 Symbol들의 주소와 이름들이다. 그리고 조사하면서 알아낸 것인데, 루트 권한으로 실행하지 않을 경우 주소값은 보여주지 않는다.

* Interrupt Vector

하드웨어 인터럽트 발생 시, CPU는 해당 Interrupt Vector의 Address로 점프한다. 그런데 아래 사진에 보면, Interrupt Vector들의 크기는 모두 2바이트이다. 서비스 루틴을 담을 수 없다.

![Interrupt_vectors](https://github.com/MagmaTart/JumpUP-2017-Summer/blob/master/mole-project/images/Interrupt_vectors.PNG)

Interrupt Vector에는 서비스 루틴이 들어가는 것이 아니라, 서비스 루틴으로 점프하기 위한 주소만 담겨져 있다.

* Pre-fetch

Register Bank 내의 명령을 실행하기 전에 새로운 명령어를 Fetch한다. 이는 속도 향상을 위한 것으로, 명령어가 수행되는 동안 Latch가 빈 상태를 막기 위한 동작이다. Pre-fetch는 명령어의 크기가 고정되어 있는 RISK 프로세서에서만 수행 가능하다.

* I/O 핀의 구조

아래 사진은 I/O 핀의 구조이다.

![IO_structure](https://github.com/MagmaTart/JumpUP-2017-Summer/blob/master/mole-project/images/IO_structure.PNG)

그냥 보면 엄청 복잡해 보이지만, 중요한 부분만 보면 된다고 소장님께서 말씀해주셨다.

이건 버퍼다.

![Buffer](https://github.com/MagmaTart/JumpUP-2017-Summer/blob/master/mole-project/images/Buffer.PNG)

여기서 버퍼는, 원래 기능과 비슷하게 전류의 흐름을 제어하는 용도로 사용된다. 우리가 평소 사용하는 DDR, PORT, PIN 레지스터들은 __D 플립플롭__이라는 소자로 이루어져 있다. D 플립플롭 1개당 한 비트이므로, 8개가 모여 1 바이트의 레지스터를 만들게 되는 것이다.

회로를 자세히 보면, DDR 레지스터의 플립플롭 하나가 버퍼의 위에 연결되어 있다. 연결된 선에서 HIGH 신호가 들어오면, PORT 레지스터의 플립플롭과 외부 I/O 포트 사이가 버퍼 내부의 연결로 인해 연결되게 된다. 버퍼로 인해 전류는 PORT에서 I/O 핀의 방향으로만 흐르므로, 신호 출력의 기능을 수행하게 된다.

반대로, 버퍼에 연결된 선에서 LOW 신호가 들어온다고 가정하자. 이렇게 되면 버퍼 내부의 연결이 끊겨, PORT의 신호가 외부 I/O 핀으로 나갈 수 없게 된다. 그러면 자연스럽게 외부 I/O 핀에서 들어온 전류가 PIN 레지스터의 플립플롭으로 흐르게 되어, 신호 입력의 기능을 수행할 수 있게 된다.

* Harvard 구조와 Von Neumann 구조

폰 노이만 구조는, CPU 내부의 Address 버스와 Data 버스를 분리하여 설계되었다. 하지만 하버드 구조는, Address와 Data가 동일한 버스로 이동하는 구조다.

# 2017/07/26
버튼 입력 처리를 인터럽트로 하기 위하여, ATmega32U4에서의 인터럽트를 다시 정리해보았다.

일단 인터럽트 관련한 처리를 하기 위해서, __interrupt.h__ 헤더 파일을 인클루드해준다.
```
#include <avr/interrupt.h>
```
모든 외부 인터럽트의 처리를 가능하게 하기 위해서, __SREG__ 레지스터의 __I__ 비트를 1로 설정해주어야 한다. 이 작업은 다행히도 ```sei()```라는 함수가 처리해 준다.

이제 인터럽트를 설정해주어야 하는데, 두 가지의 레지스터가 사용된다. 바로 EICRA, EICRB와 EIMSK이다.
ATmega32U4의 데이터시트를 보면, 총 8개의 외부 인터럽트가 존재하는 것을 알 수 있다. INT0부터 INT7 까지인데, EICRA는 INT0, INT1, INT2, INT3을 담당하고, EICRB는 INT4, INT5, INT6, INT7을 담당한다. 나는 4개의 버튼을 INT0~3을 이용해 처리할 것이므로, EICRA를 사용하기로 했다.

그리고 EICRA의 구성을 찾아보았다.

![EICRA](https://github.com/MagmaTart/JumpUP-2017-Summer/blob/master/mole-project/images/EICRA.PNG)

보다시피, ISCn0, ISCn1들의 묶음으로 이루어진 레지스터이다. 직감적으로 보아도 앞 숫자는 인터럽트 번호인 것 같다. 뒷 숫자까지 해서 각 비트의 의미를 설명해놓은 표를 찾았다.

![ISCn0_1](https://github.com/MagmaTart/JumpUP-2017-Summer/blob/master/mole-project/images/ISCn0_1.PNG)

예를 들어, ISC31 == 1이고 ISC30 == 0이면, INT3에서 하강에지 신호가 들어왔을 경우 인터럽트를 요청한다는 의미가 된다. 이 프로젝트에서는 버튼 입력을 하강에지 인터럽트로 처리할 것이므로, 0~3까지의 n에 대해서 ISCn1 = 1, ISCn0 = 0을 설정해주면 될 것이다.

이제 EIMSK 레지스터를 이용하여 INT3~INT0의 인터럽트를 허용 설정해주어야 한다. EIMSK 레지스터의 구조는 다음과 같다.

![EIMSK](https://github.com/MagmaTart/JumpUP-2017-Summer/blob/master/mole-project/images/EIMSK.PNG)

상위 4개의 비트인 INT3, INT2, INT1, INT0 비트를 1로 설정해주면 인터럽트가 허용된다.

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