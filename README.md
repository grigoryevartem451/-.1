## Отчет по практической работе №1
## Тема: Разработка CGI-приложений

**Цель работы:** Изучить базовые принципы клиент-серверного взаимодействия по протоколу HTTP, работы веб-сервера по предоставлению динамического контента на примере CGI-интерфейса.

---

## 1. Подготовка среды и настройка веб-сервера

В рамках выполнения работы были произведены следующие действия по настройке окружения:
1. Установлен веб-сервер Apache2 на виртуальную машину под управлением Linux Ubuntu:
   ```bash

   #include <stdio.h>
#include <stdlib.h>
#include <string.h>

// Функция для поиска значения параметра по его имени в query string
int get_param(const char *query, const char *param_name, char *output, size_t max_len) {
    if (!query || !param_name || !output) return 0;
    
    char search_str[64];
    snprintf(search_str, sizeof(search_str), "%s=", param_name);
    
    const char *pos = strstr(query, search_str);
    if (!pos) return 0;
    
    if (pos != query && *(pos - 1) != '&') {
        pos = strstr(pos + 1, search_str);
        if (!pos) return 0;
    }
    
    pos += strlen(search_str);
    size_t i = 0;
    
    while (*pos && *pos != '&' && i < max_len - 1) {
        output[i++] = *pos++;
    }
    output[i] = '\0';
    
    return (i > 0);
}

int main() {
    // Вывод HTTP-заголовка и пустой строки по стандарту CGI
    printf("Content-Type: text/html; charset=utf-8\n\n");
    
    printf("<html>\n<head>\n<meta charset=\"utf-8\">\n<title>Calculator - GET</title>\n</head>\n<body>\n");

    // Получаем строку параметров из окружения
    char *query = getenv("QUERY_STRING");
    
    if (!query || strlen(query) == 0) {
        printf("<p style='color:red;'>Ошибка: Отсутствуют параметры запроса (query string пуста).</p>\n");
        printf("</body>\n</html>\n");
        return 0;
    }

    char a_str[64] = {0};
    char b_str[64] = {0};
    
    // Извлекаем параметры 'a' и 'b'
    int has_a = get_param(query, "a", a_str, sizeof(a_str));
    int has_b = get_param(query, "b", b_str, sizeof(b_str));

    // Проверка наличия данных в запросе
    if (!has_a || !has_b) {
        printf("<p style='color:red;'>Ошибка: В запросе не хватает параметра 'a' или 'b'.</p>\n");
        printf("</body>\n</html>\n");
        return 0;
    }

    char *endptr_a;
    char *endptr_b;
    double a = strtod(a_str, &endptr_a);
    double b = strtod(b_str, &endptr_b);

    // Проверка успешности конвертации строки в число
    if (*endptr_a != '\0' || *endptr_b != '\0') {
        printf("<p style='color:red;'>Ошибка: Введенные параметры не являются корректными числами.</p>\n");
        printf("</body>\n</html>\n");
        return 0;
    }

    // Вывод корректного HTML-ответа в случае успеха
    double result = a + b;
    printf("<p>%g + %g = <strong>%g</strong></p>\n", a, b, result);

    printf("</body>\n</html>\n");
    return 0;
}
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

// Функция для поиска значения параметра в URL-encoded строке данных
int get_param(const char *data, const char *param_name, char *output, size_t max_len) {
    if (!data || !param_name || !output) return 0;
    
    char search_str[64];
    snprintf(search_str, sizeof(search_str), "%s=", param_name);
    
    const char *pos = strstr(data, search_str);
    if (!pos) return 0;
    
    if (pos != data && *(pos - 1) != '&') {
        pos = strstr(pos + 1, search_str);
        if (!pos) return 0;
    }
    
    pos += strlen(search_str);
    size_t i = 0;
    
    while (*pos && *pos != '&' && i < max_len - 1) {
        output[i++] = *pos++;
    }
    output[i] = '\0';
    
    return (i > 0);
}

int main() {
    // Вывод заголовков HTTP
    printf("Content-Type: text/html; charset=utf-8\n\n");
    printf("<html>\n<head>\n<meta charset=\"utf-8\">\n<title>Calculator - POST</title>\n</head>\n<body>\n");

    // Определение длины тела POST-запроса
    char *len_str = getenv("CONTENT_LENGTH");
    int len = len_str ? atoi(len_str) : 0;
    
    char data[1024] = {0};

    // Чтение строго определенного объема данных из stdin
    if (len > 0 && len < sizeof(data)) {
        fread(data, 1, len, stdin);
    } else if (len >= sizeof(data)) {
        printf("<p style='color:red;'>Ошибка: Превышен допустимый размер буфера данных.</p>\n");
        printf("</body>\n</html>\n");
        return 0;
    } else {
        printf("<p style='color:red;'>Ошибка: Получено пустое тело запроса или CONTENT_LENGTH равен нулю.</p>\n");
        printf("</body>\n</html>\n");
        return 0;
    }

    char a_str[64] = {0};
    char b_str[64] = {0};

    // Парсинг параметров из считанной строки
    int has_a = get_param(data, "a", a_str, sizeof(a_str));
    int has_b = get_param(data, "b", b_str, sizeof(b_str));

    // Валидация наличия параметров формы
    if (!has_a || !has_b) {
        printf("<p style='color:red;'>Ошибка: В переданных данных формы отсутствуют переменные 'a' или 'b'.</p>\n");
        printf("</body>\n</html>\n");
        return 0;
    }

    char *endptr_a;
    char *endptr_b;
    double a = strtod(a_str, &endptr_a);
    double b = strtod(b_str, &endptr_b);

    // Валидация корректности переданных чисел
    if (*endptr_a != '\0' || *endptr_b != '\0') {
        printf("<p style='color:red;'>Ошибка: Значения параметров не могут быть преобразованы в числа.</p>\n");
        printf("</body>\n</html>\n");
        return 0;
    }

    // Вывод успешного результата работы
    double result = a + b;
    <h2>Результат вычислений (POST):</h2>
    printf("<p>%g + %g = <strong>%g</strong></p>\n", a, b, result);

    printf("</body>\n</html>\n");
    return 0;
}
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

// Функция для поиска значения параметра в URL-encoded строке данных
int get_param(const char *data, const char *param_name, char *output, size_t max_len) {
    if (!data || !param_name || !output) return 0;
    
    char search_str[64];
    snprintf(search_str, sizeof(search_str), "%s=", param_name);
    
    const char *pos = strstr(data, search_str);
    if (!pos) return 0;
    
    if (pos != data && *(pos - 1) != '&') {
        pos = strstr(pos + 1, search_str);
        if (!pos) return 0;
    }
    
    pos += strlen(search_str);
    size_t i = 0;
    
    while (*pos && *pos != '&' && i < max_len - 1) {
        output[i++] = *pos++;
    }
    output[i] = '\0';
    
    return (i > 0);
}

int main() {
    // Вывод заголовков HTTP
    printf("Content-Type: text/html; charset=utf-8\n\n");
    printf("<html>\n<head>\n<meta charset=\"utf-8\">\n<title>Calculator - POST</title>\n</head>\n<body>\n");

    // Определение длины тела POST-запроса
    char *len_str = getenv("CONTENT_LENGTH");
    int len = len_str ? atoi(len_str) : 0;
    
    char data[1024] = {0};

    // Чтение строго определенного объема данных из stdin
    if (len > 0 && len < sizeof(data)) {
        fread(data, 1, len, stdin);
    } else if (len >= sizeof(data)) {
        printf("<p style='color:red;'>Ошибка: Превышен допустимый размер буфера данных.</p>\n");
        printf("</body>\n</html>\n");
        return 0;
    } else {
        printf("<p style='color:red;'>Ошибка: Получено пустое тело запроса или CONTENT_LENGTH равен нулю.</p>\n");
        printf("</body>\n</html>\n");
        return 0;
    }

    char a_str[64] = {0};
    char b_str[64] = {0};

    // Парсинг параметров из считанной строки
    int has_a = get_param(data, "a", a_str, sizeof(a_str));
    int has_b = get_param(data, "b", b_str, sizeof(b_str));

    // Валидация наличия параметров формы
    if (!has_a || !has_b) {
        printf("<p style='color:red;'>Ошибка: В переданных данных формы отсутствуют переменные 'a' или 'b'.</p>\n");
        printf("</body>\n</html>\n");
        return 0;
    }

    char *endptr_a;
    char *endptr_b;
    double a = strtod(a_str, &endptr_a);
    double b = strtod(b_str, &endptr_b);

    // Валидация корректности переданных чисел
    if (*endptr_a != '\0' || *endptr_b != '\0') {
        printf("<p style='color:red;'>Ошибка: Значения параметров не могут быть преобразованы в числа.</p>\n");
        printf("</body>\n</html>\n");
        return 0;
    }

    // Вывод успешного результата работы
    double result = a + b;
    <h2>Результат вычислений (POST):</h2>
    printf("<p>%g + %g = <strong>%g</strong></p>\n", a, b, result);

    printf("</body>\n</html>\n");
    return 0;
}
