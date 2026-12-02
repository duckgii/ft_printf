<div align="center">

# ft_printf

**가변 인자를 받아 `printf`의 주요 변환 지정자를 출력하는 정적 라이브러리**

![C](https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=black)
![42Seoul](https://img.shields.io/badge/42Seoul-Circle_1-000000?style=flat-square)
![score](https://img.shields.io/badge/score-100%25-2EA043?style=flat-square)
![stdarg](https://img.shields.io/badge/stdarg.h-variadic-555555?style=flat-square)

</div>

> 42서울 1서클 과제입니다. 구현하면서 정리한 내용은 블로그 글 [그거 기능이에요](https://duckgi.tistory.com/8)에 적었습니다. 이후 push_swap과 fract-ol에서 출력용으로 다시 썼습니다.

## 과제 소개

`stdarg.h`의 `va_start`, `va_arg`, `va_end`로 가변 인자를 꺼내, 표준 `printf`처럼 출력하고 출력한 글자 수를 돌려주는 `ft_printf`를 만드는 과제입니다. 출력은 `write`로만 합니다.

```c
int ft_printf(const char *format, ...);
```

## 지원하는 지정자

| 지정자 | 출력 | 처리 함수 |
|:--:|:--|:--|
| `%c` | 문자 하나 | `print_c` |
| `%s` | 문자열. `NULL`이면 `(null)` 출력 | `print_s` |
| `%p` | 포인터 주소를 `0x` + 16진수로 | `print_ptos` |
| `%d` `%i` | 부호 있는 10진수 | `print_itos` |
| `%u` | 부호 없는 10진수 | `print_utos` |
| `%x` `%X` | 16진수 소문자 / 대문자 | `print_xtos` |
| `%%` | `%` 문자 | |

## 구현 방식

- `ft_printf`는 `%`가 나오기 전까지의 일반 문자를 출력하는 `before_p`와, `%` 다음 지정자를 보고 처리 함수로 넘기는 `after_p`로 나뉩니다. 지정자마다 함수를 따로 두어서 새 지정자를 넣을 때 `after_p`에 분기 하나만 더하면 됩니다.
- 숫자는 가장 큰 자릿값부터 나눠 가며 한 글자씩 출력합니다. `%d`는 `long long`으로 바꾼 뒤 부호를 처리해 `INT_MIN`도 그대로 찍힙니다.
- 16진수는 `"0123456789abcdef"` 문자열을 인덱스로 찾아 진법을 바꿉니다.
- 출력한 글자 수는 포인터로 넘긴 카운터 하나에 모아 마지막에 반환합니다. `write`가 실패하면 그 자리에서 `-1`을 반환합니다.
- 서식 문자열이 `%`로 끝나면 그때까지 센 글자 수를 반환하고, 모르는 지정자는 그 문자를 그대로 출력합니다.

## 실행 가이드

아래 화면은 GitHub Actions의 Ubuntu(x86_64, gcc 15) 가상 머신에서 실제로 실행한 결과입니다. 순서대로 따라 하면 `printf.a`를 만들고 표준 `printf`와 결과를 나란히 비교해 볼 수 있습니다.

> Apple Silicon(M1 이후) Mac에서는 테스트가 세그폴트로 멈춥니다. 이유와 확인 방법은 아래 [자주 나는 문제](#자주-나는-문제)에 적었습니다. 42서울 클러스터의 Intel iMac이나 Linux(x86_64)에서는 그대로 동작합니다.

### 준비물

| 운영체제 | 설치 명령 |
|:--|:--|
| Ubuntu | `sudo apt install build-essential git` |
| macOS (Intel) | `xcode-select --install` |

설치가 끝났으면 버전이 나오는지 확인합니다.

```bash
uname -sm
cc --version
make --version
```

<img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/main/assets/ft_printf/00-env.png" width="720" alt="도구 확인">

### 1단계. 코드 받기

```bash
git clone https://github.com/duckgii/ft_printf.git
cd ft_printf
ls
```

`ft_printf.c`, `print_format.c`, `print_format2.c`, `ft_printf.h`, `Makefile`이 보이면 됩니다.

<img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/main/assets/ft_printf/01-clone.png" width="720" alt="코드 받기">

### 2단계. 라이브러리 빌드

```bash
make
ls -l printf.a
```

`.c` 파일 3개가 `-Wall -Wextra -Werror`로 컴파일되고, `ar rc`로 `printf.a`가 만들어집니다. 라이브러리 이름이 `libftprintf.a`가 아니라 `printf.a`인 점에 주의하세요.

<img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/main/assets/ft_printf/02-make.png" width="720" alt="make">

### 3단계. 테스트 코드 만들기

같은 폴더에 `main.c`를 만들고 아래 코드를 붙여 넣습니다. 같은 서식을 `ft_printf`와 표준 `printf`로 한 번씩 찍고, 두 함수가 돌려준 글자 수를 비교합니다.

<details>
<summary><b>main.c 펼치기</b></summary>

```c
#include <stdio.h>
#include <limits.h>
#include "ft_printf.h"

int	main(void)
{
	int		ret1;
	int		ret2;
	int		x;
	char	*null_str;

	x = 42;
	null_str = NULL;
	ret1 = ft_printf("ft_printf | %c %s %d %i %u\n", 'A', "hello", -42, INT_MIN, UINT_MAX);
	ret2 = printf("   printf | %c %s %d %i %u\n", 'A', "hello", -42, INT_MIN, UINT_MAX);
	fflush(stdout);
	printf("return: %d / %d\n\n", ret1, ret2);
	fflush(stdout);
	ret1 = ft_printf("ft_printf | %x %X %p %%\n", 255, 255, &x);
	ret2 = printf("   printf | %x %X %p %%\n", 255, 255, &x);
	fflush(stdout);
	printf("return: %d / %d\n\n", ret1, ret2);
	fflush(stdout);
	ret1 = ft_printf("ft_printf | %d %d %u %x\n", 0, INT_MAX, 0, 0);
	ret2 = printf("   printf | %d %d %u %x\n", 0, INT_MAX, 0, 0);
	fflush(stdout);
	printf("return: %d / %d\n\n", ret1, ret2);
	fflush(stdout);
	ret1 = ft_printf("ft_printf | %s\n", null_str);
	ret2 = printf("   printf | %s\n", null_str);
	fflush(stdout);
	printf("return: %d / %d\n", ret1, ret2);
	return (0);
}
```

</details>

<img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/main/assets/ft_printf/03-main.png" width="720" alt="main.c 내용">

### 4단계. 컴파일하고 실행

```bash
cc -Wall -Wextra -Werror main.c printf.a -o printf_test
./printf_test
```

<img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/main/assets/ft_printf/04-test.png" width="720" alt="테스트 실행">

결과를 읽는 법:

- 줄마다 위가 `ft_printf`, 아래가 표준 `printf` 결과입니다. 두 줄이 글자 하나까지 같아야 합니다.
- `return: 47 / 47`처럼 두 함수가 돌려준 출력 글자 수도 같습니다.
- `INT_MIN`(-2147483648), `UINT_MAX`(4294967295), `%p`의 `0x` 주소, `NULL` 문자열의 `(null)`까지 표준과 같게 나옵니다. 주소 값은 실행할 때마다 달라집니다.

### 5단계. 정리

```bash
make fclean
```

오브젝트 파일과 `printf.a`가 지워집니다. 테스트용 `main.c`와 `printf_test`는 직접 지우면 됩니다.

<img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/main/assets/ft_printf/05-fclean.png" width="720" alt="make fclean">

Makefile 명령 정리:

| 명령 | 하는 일 |
|:--|:--|
| `make` | `printf.a` 생성 |
| `make clean` | 오브젝트 파일(.o) 삭제 |
| `make fclean` | `printf.a`까지 삭제 |
| `make re` | `fclean` 후 다시 빌드 |

### 자주 나는 문제

**Apple Silicon Mac에서 `ft_printf | A` 뒤에 `Segmentation fault`가 납니다.**

<img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/main/assets/ft_printf/90-mac-segfault.png" width="720" alt="Apple Silicon 세그폴트">

`ft_printf`가 `va_list`를 `after_p(str, print_list, &return_len)`처럼 값으로 넘기기 때문입니다. x86_64에서는 `va_list`가 배열 타입이라 함수 안에서 `va_arg`로 읽은 위치가 호출한 쪽에도 남습니다. arm64 macOS에서는 `va_list`가 포인터 하나라서 복사본만 움직이고, 다음 지정자가 다시 첫 번째 인자를 읽습니다. 위 화면에서는 `%c`로 `'A'`를 찍은 뒤 `%s`가 또 `'A'`를 문자열 주소로 읽어 멈췄습니다.

테스트는 Linux(x86_64)나 Intel Mac에서 실행하세요. 이 가이드의 화면도 Ubuntu x86_64에서 찍었습니다.

**`undefined reference to ft_printf` 또는 `Undefined symbols`가 나옵니다.**

컴파일 명령에 `printf.a`를 빠뜨렸거나, 2단계 `make`를 하지 않은 경우입니다. `cc main.c printf.a`처럼 `main.c` 뒤에 라이브러리를 적어야 합니다.

## 파일 구조

```
.
├── ft_printf.h        함수 원형
├── ft_printf.c        ft_printf, before_p(일반 문자), after_p(지정자 분기)
├── print_format.c     %d %i %u %x %X
├── print_format2.c    %p %c %s
└── Makefile
```
