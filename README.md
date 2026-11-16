# Домашнее задание к работе 11

## Условие задачи
Создать структуру для хранения записи «Современный роман» (Вариант 26). Организовать ввод трех значений структур. Выполнить обработку 3 переменных структурного типа согласно варианту: отбор записей по условию.

**Поля записи:**
*   название
*   автор
*   количество страниц
*   средняя оценка по отзывам (от 0 до 10 баллов)
*   год издания

**Условие отбора:** Вывести данные о романах с количеством страниц от 100 до 200 и оценкой больше 5.

## 1. Алгоритм и блок-схема

### Алгоритм
1. **Начало**
2. Установить кодировку консоли (1251) для корректного отображения кириллицы.
3. Объявить структуру `novel` (синоним `R`) с полями: `title`, `author`, `pages`, `rating`, `year`.
4. В функции `main` объявить три переменные типа `R`: `a`, `b`, `c`.
5. Последовательно вызвать функцию `get_input` для ввода данных каждого романа (запрашиваются название, автор, страницы, оценка, год).
6. Инициализировать счетчик найденных книг `found = 0`.
7. Вывести заголовок "Романы с количеством страниц от 100 до 200 и оценкой больше 5:".
8. Проверить каждый роман с помощью функции `check`:
   - Если роман удовлетворяет условию (`pages >= 100` И `pages <= 200` И `rating > 5`), вывести его данные через `put_output` и увеличить `found` на 1.
9. Если `found == 0`, вывести сообщение "Подходящих романов нет.".
10. Вывести заголовок "Книга с наибольшим количеством страниц:".
11. Вызвать функцию `max_pages`, которая:
    - Находит максимальное значение `pages` среди трех книг.
    - Выводит данные всех книг (через `put_output`), у которых количество страниц равно максимуму.
12. **Конец**

### Блок-схема

<img width="430" height="929" alt="image" src="https://github.com/user-attachments/assets/1b110a46-4478-47d7-b410-5ad1c2fdd34b" />



## 2. Реализация программы

```c
#define _CRT_SECURE_NO_WARNINGS
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <locale.h>

struct novel
{
    char title[100];
    char author[100];
    int pages;
    double rating;
    int year;
};
typedef struct novel R;

void get_input(R* x);
void put_output(R x);
int check(R x);
void max_pages(R a, R b, R c);

int main() {
    system("chcp 1251");
    R a, b, c;
    int found = 0;
    
    puts("Введите данные первого романа");
    get_input(&a);
    puts("Введите данные второго романа");
    get_input(&b);
    puts("Введите данные третьего романа");
    get_input(&c);
    
    puts("\nРоманы с количеством страниц от 100 до 200 и оценкой больше 5:");
    if (check(a)) {
        put_output(a);
        found++;
    }
    if (check(b)) {
        put_output(b);
        found++;
    }
    if (check(c)) {
        put_output(c);
        found++;
    }
    
    if (found == 0)
        puts("Подходящих романов нет.");
        
    puts("Книга с наибольшим количеством страниц: ");
    max_pages(a, b, c);
    return 0;
}

void get_input(R* x)
{
    printf("Название: ");
    scanf(" %99[^\n]", x->title);
    printf("Автор: ");
    scanf(" %99[^\n]", x->author);
    printf("Количество страниц: ");
    scanf("%d", &x->pages);
    printf("Средняя оценка (0-10): ");
    scanf("%lf", &x->rating);
    printf("Год издания: ");
    scanf("%d", &x->year);
}

int check(R x)
{
    return x.pages >= 100 && x.pages <= 200 && x.rating > 5;
}

void put_output(R x)
{
    printf("Название: %s | Автор: %s | Страниц: %d | Оценка: %.1f | Год: %d\n",
        x.title, x.author, x.pages, x.rating, x.year);
}

void max_pages(R a, R b, R c)
{
    int max = a.pages;
    if (b.pages > max) {
        max = b.pages;
    }
    if (c.pages > max) {
        max = c.pages;
    }

    if (a.pages == max) {
        put_output(a);
    }
    if (b.pages == max) {
        put_output(b);
    }
    if (c.pages == max) {
        put_output(c);
    }
}
```

## 3. Результаты работы программы

<img width="980" height="512" alt="image" src="https://github.com/user-attachments/assets/27c545cd-04d1-4b96-8885-cab1fb1038b9" />


## 4. Информация о разработчике

Сергеенков Дмитрий бИЦТ-261
