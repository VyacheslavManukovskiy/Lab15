# Лабораторная работа N15
## Домашнее задание
В двумерном массиве хранится информация о зарплате 18 человек за каждый месяц года. Составьте программу для расчёта средней зарплаты за любой месяц
### Алгоритм и блок-схема
### Алгоритм
1. Начало
2. Ввод данных
3. Составления условия и программы
4. Конец
### Блок-схема
![diagram](zadanie15.png)
## Реализация программы
```c #define _CRT_SECURE_NO_WARNINGS
#include <stdio.h>
#include <locale.h>
#include <stdlib.h>
#include <time.h>

#define MAX_ROW 20
#define MAX_COL 20
#define N 7
#define PEOPLE 18
#define MONTHS 12


int task1(void);
int task2(void);
int task3(void);
void trans(int s[N][N], int d[N][N]);
void init(int m[N][N]);
void print(int m[N][N]);
void initSalary(int s[PEOPLE][MONTHS]);
void printSalary(int s[PEOPLE][MONTHS]);
double avgSalary(int s[PEOPLE][MONTHS], int month);

int main(void) {
    srand((unsigned int)time(NULL));
    setlocale(LC_CTYPE, "RUS");
    task1();
    task2();
    task3();
    return 0;
}

int task1(void) {
    int rows, cols;
    double matrix[MAX_ROW][MAX_COL];

    printf("Введите количество строк: ");
    scanf("%d", &rows);
    printf("Введите количество столбцов: ");
    scanf("%d", &cols);

    if (rows <= 0 || rows > MAX_ROW || cols <= 0 || cols > MAX_COL) {
        printf("неправильная размерность\n");
        return 1;
    }

    for (int i = 0; i < rows; i++) {
        for (int j = 0; j < cols; j++) {
            matrix[i][j] = (double)(i + 1) / (j + 1);
        }
    }

    printf("сформированный массив:\n");
    printf("       ");
    for (int j = 0; j < cols; j++) {
        printf("[%d]    ", j);
    }
    printf("\n");

    for (int i = 0; i < rows; i++) {
        printf("[%d] ", i);
        for (int j = 0; j < cols; j++) {
            printf("%6.2f ", matrix[i][j]);
        }
        printf("\n");
    }

    int target;
    printf("Введите номер строки (от 0 до %d) для поиска минимума: ", rows - 1);
    scanf("%d", &target);

    if (target >= 0 && target < rows) {
        double min_val = matrix[target][0];
        int min_col = 0;
        for (int j = 1; j < cols; j++) {
            if (matrix[target][j] < min_val) {
                min_val = matrix[target][j];
                min_col = j;
            }
        }
        printf("Минимальный элемент в строке %d: %.2f (столбец %d)\n", target, min_val, min_col);
    }
    else {
        printf("неправильный номер строки\n");
    }

    return 0;
}

int task2(void) {
    int m[N][N], t[N][N];

    init(m);

    printf("Исходная матрица:\n");
    print(m);

    int c22 = 0;
    for (int i = 0; i < N; i++)
        if (m[i][1] < -5) c22++;
    printf("количество элементов второго столбца массива, меньших -5: %d\n", c22);

    int c23 = 0;
    for (int j = 0; j < N; j++)
        for (int i = 0; i < N - 1; i++)
            if (m[i][j] == m[i + 1][j]) c23++;
    printf("пары одинаковых соседних элементов в одной строке: %d\n", c23);

    int max = m[0][0], r = 0, c = 0;
    for (int i = 0; i < N; i++) {
        for (int j = 0; j < N; j++) {
            if (m[i][j] > max) {
                max = m[i][j];
                r = i;
                c = j;
            }
            else if (m[i][j] == max && i > r) {
                r = i;
                c = j;
            }
        }
    }
    printf("координаты максимального элемента: [%d][%d] = %d\n", r, c, max);

    trans(m, t);
    printf("Транспонированная матрица:\n");
    print(t);
    return 0;
}

void init(int m[N][N]) {
    for (int i = 0; i < N; i++)
        for (int j = 0; j < N; j++)
            m[i][j] = rand() % 21 - 10;
}

void print(int m[N][N]) {
    for (int i = 0; i < N; i++) {
        for (int j = 0; j < N; j++)
            printf("%4d ", m[i][j]);
        printf("\n");
    }
}

void trans(int s[N][N], int d[N][N]) {
    for (int i = 0; i < N; i++)
        for (int j = 0; j < N; j++)
            d[i][j] = s[j][i];
}

// ДЗ

int task3(void) {
    int salary[PEOPLE][MONTHS];
    int month;

    initSalary(salary);
    printf("Зарплата (строки - люди, столбцы - месяцы):\n");
    printSalary(salary);

    printf("Введите номер месяца (1-12): ");
    if (scanf("%d", &month) != 1 || month < 1 || month > MONTHS) {
        printf("Неверный номер месяца\n");
        return 1;
    }
    printf("Средняя зарплата за месяц %d: %.2f\n", month, avgSalary(salary, month));
    return 0;
}

void initSalary(int s[PEOPLE][MONTHS]) {
    for (int i = 0; i < PEOPLE; i++)
        for (int j = 0; j < MONTHS; j++)
            s[i][j] = 30000 + rand() % 701 * 100;
}

void printSalary(int s[PEOPLE][MONTHS]) {
    for (int i = 0; i < PEOPLE; i++) {
        for (int j = 0; j < MONTHS; j++)
            printf("%7d ", s[i][j]);
        printf("\n");
    }
}

double avgSalary(int s[PEOPLE][MONTHS], int month) {
    double sum = 0;
    for (int i = 0; i < PEOPLE; i++)
        sum += s[i][month - 1];
    return sum / PEOPLE;
}
