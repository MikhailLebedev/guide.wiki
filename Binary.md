# Задания по бинарщине
  
## Задания по реверсу.  
Качаем IDA Pro (можно написать мне в телегу @leb_mv)
***  
**1.1** Reverse_task_1 150 баллов  
Открываем файл в IDA, переходим в функцию main, видим следующую картину.
![](/MikhailLebedev/guide/blob/master/task1_1.png)
![](/MikhailLebedev/guide/blob/master/task1_2.png)
Красным отмечены терминальные вершины графа выполнения
Некоторые метки и функции также переименованы для удобства (кнопочка N).  
Можно открыть псевдокод (F5), но он кривой, на него стоит посмотреть чтобы понять вызов каких функций происходит и с какими аргументами, а дальше самому составить псевдокод по графу.
```
bool __fastcall check_serial(const char *cd_key)
{
    const char *last_symbol; // rdx
    bool result; // al
    unsigned __int64 some_value; // r14
    unsigned __int64 index; // rbx
    __int64 current_char; // rbp
    last_symbol = &cd_key[strlen(cd_key)];
    result = 0;
    if ( last_symbol - cd_key == 19 )
    {
        some_value = 0x1337;
        index = 0;
        while ( index > 14 || !((1 << index) & 0x4210) )
        {
            current_char = cd_key[index];
            if ( !strchr("ABCDEFGHJLKMNPQRTUVWXYZ2346789", (char)current_char) ) \IOS015
              return 0;
            if ( index <= 4 )
            {
              LABEL_5:
            }
            else
            {
              some_value = current_char + 31 * some_value;
            }
            if ( index == 19 )
                return some_value % 0xC5C10 == some_check((__int64)cd_key);
            ++index;
        }
        if ( cd_key[index] != 45 )
            return 0;
        goto LABEL_5;
    }
    return result;
}
```
После анализа у меня получилось что-то такое
```
int check(cd_key) {
    some_value = 0x1337;
    while(1) {
        if (!((1 << index) & 0x4210)) {
            if (!check_symbol()) {
                return 0;
            }
            if (index > 4) {
                some_value = current_char + 31 * some_value;
            }
        } else {
            if(key[index] != 45) {
                return 0;
            }
        }
        ++index;
        if (index == 19) {
            return some_value % 0xC5C10 == final_check(cd_key);
        }
    }
}
```
Также смотрим псевдокод для функции которую я переименовал в final_check
```
int final_check(cd_key) {
    int index;
    int result;
    int current_char;

    index = 0;
    result = 0;
    do {
        current_char = cd_key[index++];
        result = 30 * result + pos_in_symbols_string(current_char);
    }
    while (index != 4);
    return result;
}
```
Как видно результатом проверки входной строки является  
```return some_value % 0xC5C10 (810000) == final_check(cd_key);```  
Ключ выглядит как строка XXXX-XXXX-XXXX-XXXX  
some_value вычисляется для последних трех квартетов  
final_check для первого квартета  
т.к. символов 30, то можно подобрать символы в первом квартете так, чтобы значение final_check было равно любому числу в интервале [0,810000).  
Таким образом ключ генерируется по следующему алгоритму:   
Случайным образом генерируем последние три октета из возможных символов, а затем вычисляем первый октет.  
```
#include <stdio.h>
#include <strings.h>
#include <stdint.h>
#include <stdlib.h>
#include <time.h>

uint64_t checksum(char *string) {
    uint64_t res = 0x1337;
    for (int i = 0; i < 12; ++i) {
        res = res * 31 + string[i];
    }
    return res;
}

int main() {
    srand(time(NULL));
    char symbols[31] = "ABCDEFGHJLKMNPQRTUVWXYZ2346789";
    char key[17];
    char cd_key[20];
    cd_key[4] = 45;
    cd_key[9] = 45;
    cd_key[14] = 45;
    cd_key[19] = 0;
    key[16] = 0;
    for (int i = 4; i < 16; ++i) {
        key[i] = symbols[rand() % 30];
    }
    int val = checksum(&key[4]) % 810000;
    for (int i = 3; i >= 0; --i) {
        key[i] = symbols[val % 30];
        val /= 30;
    }
    for (int i = 0; i < 16; ++i) {
        cd_key[i + i / 4] = key[i];
    }
    printf("%s\n", cd_key);
    return 0;
}
```
Аналогичный код на питоне (но это не точно):
```
import random

def calc1(string):
    symbols = "ABCDEFGHJLKMNPQRTUVWXYZ2346789"
    res = 0
    for c in string:
        res = res * 30 + symbols.find(c)
    return res

def calc2(string):
    res = 4919
    for c in string:
        tmp = res
        res = res * 32
        res = int.from_bytes(res.to_bytes(30, byteorder="little")[0:8], "little")
        res = res - tmp + ord(c)
    return res

if __name__ == "__main__":
    symbols = "ABCDEFGHJLKMNPQRTUVWXYZ2346789"
    key = ""
    for i in range(12):
        key += symbols[random.randint(0,len(symbols) - 1)]
    #key = "G7AV4QNK77PX"
    val = calc2(key) % 810000
    for i in range(4):
        key = symbols[val % 30] + key
        val //= 30
    print("{}-{}-{}-{}".format(key[0:4], key[4:8], key[8:12], key[12:16]))
```
***
**1.2** Reverse_task_2 150 баллов  

***
  
## Задания по эксплоитам.
**2.b** Bonus  
Загружаем [эту](/MikhailLebedev/guide/blob/master/magic_solution.bmp) картинку и разглядываем флаг  
