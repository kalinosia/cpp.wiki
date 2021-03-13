## Memory

#### 1 bit to dwie opcje: 0 lub 1 - jest lub nie ma

### 1 bajt to 8 bitów, czyli 2 do potęgi 8

2^8 = 256

sizeof(char) = 1, czyli 1 bajt = 8 bitów = -128 do 128 

sizeof(int) = 4 = sizeof(long) = sizeof(float)

sizeof(long long) = 8 = sizeof(double)

sizeof(long double) = 12

##### sizeof( _POINTER_ ) = 8 {sizeof(int*)=sizeof(char*)=sizeof(string*) on a 64-bit machine !!! on 32 -> 4

https://en.cppreference.com/w/cpp/language/sizeof



***


# Advance

## Character types
* char	Exactly one byte in size. At least 8 bits.
* char16_t	Not smaller than char. At least 16 bits.
* char32_t	Not smaller than char16_t. At least 32 bits.
* wchar_t	Can represent the largest supported character set.

## Integer types (signed)
* signed char	Same size as char. At least 8 bits.
* signed short int	Not smaller than char. At least 16 bits.
* signed int	Not smaller than short. At least 16 bits.
* signed long int	Not smaller than int. At least 32 bits.
* signed long long int	Not smaller than long. At least 64 bits.

## Integer types (unsigned)
* unsigned char	(same size as their signed counterparts)
* unsigned short int -||-
* unsigned int -||-
* unsigned long int -||-
* unsigned long long int -||-

## Floating-point types
* float	
* double	Precision not less than float
* long double	Precision not less than double

