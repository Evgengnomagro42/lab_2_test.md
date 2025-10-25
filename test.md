
# 1. Найдите в программе ошибки, представите ниже рабочий вариант программы.//надо писать int
## с ошибками
cpp
```
nt main() {
//выход за предел диапазона, надо int вместо short
 short a;
 a(65599);
// надо в имени переменной букву на английском языке вместо цифры
 int 5 = 4;
// надо в имени переменной букву на английском языке вместо русской буквы
int л = 4;
char ch;
// нужна копирующая инициализация через =
 ch{5};
 float f;
 f = 3,2;
//вторая } лишняя 
}}
```
## исправленный
cpp
```
int main() {
 int a;
 a=(65599);
 int s = 4;
int d = 4;
char ch;
 ch='5';
 float f;
 f = 3,2;
}

# 2. Какие значения выводит эта программа?
## а) Почему z выводит неожиданные значения?
cpp
```
#include <iostream>
int main() {
 int x = 5;
 x = x - 2;
 //a
 std::cout << x << std::endl; // 3
 int y = x;
 //b
 std::cout << y << std::endl; // 3
 //c
 std::cout << x + y << std::endl; // 6
 //d
 std::cout << x << std::endl; // 3
 int z;
 //e
 std::cout << z << std::endl; // мусор из буфера  обмена
}
```
## b)
cpp
```
#include <iostream>
int main() {
 int x = 1;
 x = x++;
 std::cout << x << "\n";// 1 с предупреждением от компилятора насчёт инкремента
}

## c)
cpp
```
#include <iostream>
int main(){
 int x = 1;
 std::cout << ++x << "\n";//2
}

# 3. Найдите в программе ошибки, можно только что-то добавлять убирать нельзя, и выведите
результат.
## a)
### с ошибками
cpp
```
const int option_1 = 0;
const int option_2 = 1;
const int option_3 = 2;
const int option_4 = 3;
const int option_5 = 4;
const int option_6 = 5;
const int option_7 = 6;
const int option_8{7};
// нужна ) после (
int main( {
 bitset<8> bits(0x4);
 bits.set(option_1);
 bits.flip(option_3);
 bits.reset(option_7);
 // во всех строках надо cout  вместо cin
 // перед n надо \ вместо /
 cin << "Bit 1 has value: " << bits.test(option_1) << '/n';
 // Надо " перед Bit. надо option_3 в ()
 cin << Bit 3 has value: " << bits.test() << '\n';
 // надо option_7 в (). надо вторую < перед '\n'
 cin << "Bit 7 has value: " << bits.test() < '\n';
 // надо ' после \n
 cin<< "All the bits: " << bits << '\n;
}
```
### исправленный
cpp
```
const int option_1 = 0;
const int option_2 = 1;
const int option_3 = 2;
const int option_4 = 3;
const int option_5 = 4;
const int option_6 = 5;
const int option_7 = 6;
const int option_8{7};
int main() {
 bitset<8> bits(0x4);
 bits.set(option_1);
 bits.flip(option_3);
 bits.reset(option_7);
 cout << "Bit 1 has value: " << bits.test(option_1) << '\n';//1
 cout << "Bit 3 has value: " << bits.test(option_3) << '\n';//0
 cout << "Bit 7 has value: " << bits.test(option_7) << '\n';//0
 cout<< "All the bits: " << bits << '\n';//00000001
 }
```
## b)
### с ошибками
cpp
```
//надо {
int main()
 //надо ); после 3
 uint8_t a(1), uint8_t b(1), c(3
 a = a < 1;
 // во всех  трёх скобках надо %d перед \n
 printf("a: \n", a)
 b <<= 1;
 printf("b: \n", b);
 c |= 1;
 // надо f после print , c) после ", потом ;
 print("c: \n"
 ```
 ### исправленный
 cpp
 ```
 int main(){
 uint8_t a(1), b(1), c(3);
 a = a < 1;
 printf("a: %d\n", a);//0
 b <<= 1;
 printf("b: %d\n", b);//2
 c |= 1;
 printf("c: %d\n", c);//3
 }
 ```
 ## c)
 ### с ошибками
 cpp
 ```
 int main() {
 // 8 в восьмеричной системе надо писать, как 10
 int x (08);
 std::cout << "x: " << x < endl;
 int y = 0x5;
 std::cout << "y: " < y << stdendl;
 int bin(0);
 bin = 0b101
 out << "bin 0b101: " << bin << std::endl
}
```
### исправленный
cpp
```
int main() {
 int x (010);
 std::cout << "x: " << x << endl;//8
 int y = 0x5;
 std::cout << "y: " << y << std::endl;//5
 int bin(0);
 bin = 0b101;
 cout << "bin 0b101: " << bin << std::endl;//5
}
```
## d)
### с ошибками
cpp
```
int main() {
 int x{8};
 //надо писать hex и std::endl
 std::cout << "hex: " << h << x << ndl;
 //надо писать oct
 std::cout << "oct: " << o<< x << std::endl;
 //надо писать std::cout
 out << "dec: " << dec << x << std::endl;
}
```
### исправленный
cpp
```
int main() {
 int x{8};
 std::cout << "hex: " << hex << x << std::endl;//8
 std::cout << "oct: " << oct<< x << std::endl;//10
 cout << "dec: " << dec << x << std::endl;//8
}
```
# 4 Вычислите следующие выражения:
## a) 
cpp
```
(true или false):
(true && true) || false
(false && true) || true
(false && true) || false || true
(5 > 6 || 4 > 3) && (7 > 8)
!(7 > 6 || 3 > 4)
    cout<<boolalpha<<(true && true) || false;
    cout<<"\n";
    cout<<boolalpha<<(false && true) || true;
    cout<<"\n";
    cout<<boolalpha<<(false && true) || false || true;
    cout<<"\n";
    cout<<(5 > 6 || 4 > 3) && (7 > 8);
    cout<<"\n";
    cout<<!(7 > 6 || 3 > 4);
    cout<<"\n";
```
## b) Какой результат 0110 >> 2 в двоичной системе счисления?
cpp
```
bitset <8>  bin(0110 >> 2);
cout<<bin<<"\n" ;
```
## c) Какой результат 5 & 12 в десятичной системе счисления?
cpp
```
cout<<dec<<(5 & 12)<<"\n";
```
## d) Какой результат 5 ^ 12 в десятичной системе счисления?
cpp
```
cout<<dec<<(5 ^ 12)<<"\n";
```
## 5 Конвертируйте двоичное число 0100 1101 в десятичную систему счисления.
cpp
```
(0 * 128) + (1 * 64) + (0 * 32) + (0 * 16) + (1 * 8) + (1 * 4) + (0 * 2) + (1 * 1) = 77
```
