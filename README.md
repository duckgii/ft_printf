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

## 사용법

```bash
make          # printf.a 생성
make clean    # 오브젝트 파일(.o) 삭제
make fclean   # printf.a까지 삭제
make re       # fclean 후 다시 빌드
```

```c
#include "ft_printf.h"

int main(void)
{
    int len = ft_printf("%s %d %u %x %X %p\n", "42seoul", -42, 42u, 255, 255, &len);

    ft_printf("출력한 글자 수: %d\n", len);
    return (0);
}
```

```bash
cc main.c printf.a
```

## 파일 구조

```
.
├── ft_printf.h        함수 원형
├── ft_printf.c        ft_printf, before_p(일반 문자), after_p(지정자 분기)
├── print_format.c     %d %i %u %x %X
├── print_format2.c    %p %c %s
└── Makefile
```
