#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <limits.h>

#define TEXT_SIZE 100

/* Basahon ang integer ug i check kung naa sa gitugot nga range. */int readInt(const char *prompt, int min, int max) {
    int value, result, ch;

    while (1) {
        printf("%s", prompt);
        result = scanf("%d", &value);

        while ((ch = getchar()) != '\n' && ch != EOF) {
            /* Limpyuhan ang mga nabilin input. */
        }

        if (result == 1 && value >= min && value <= max) {
            return value;
        }

        printf("Mali nga input. Sudlan dayon og numero gikan sa %d hangtod %d.\n",
               min, max);
    }}
/* Basahon ang text og hawaon ang mga newline. */void readText(const char *prompt, char text[], int size) {
    size_t i;

    while (1) {
        printf("%s", prompt);

        if (fgets(text, size, stdin) == NULL) {
            printf("\nWalay input. mohunong ang program.\n");
            exit(1);
        }

        text[strcspn(text, "\r\n")] = '\0';

        if (text[0] == '\0') {
            printf("Dili puwede nga walay sulod ang tubag.\n");
            continue;
        }

        /* Ilisan ang | para dili madaot ang format sa file. */
        for (i = 0; text[i] != '\0'; i++) {
            if (text[i] == '|') {
                text[i] = '/';
            }
        }

        return;
    }}
int main(void) {
    FILE *file, *tempFile;
    char line[300];
    char oldDescription[TEXT_SIZE];
    char newDescription[TEXT_SIZE];
    int itemNumber, id, total, current;
    int newTotal, newCurrent;
    int found = 0;

    itemNumber = readInt("Item number nga utruhom: ", 1, INT_MAX);

    file = fopen("items.txt", "r");
    if (file == NULL) {
        printf("Wala nakita ang items.txt. i check sa una kung naa bay inventory.\n");
        return 1;
    }

    tempFile = fopen("items.tmp", "w");
    if (tempFile == NULL) {
        printf("Dili makahimo sa temporary file.\n");
        fclose(file);
        return 1;
    }

    /* Basahon ang matag item; ang gipili nga item ra ang usbon. */
    while (fgets(line, sizeof(line), file) != NULL) {
        if (sscanf(line, "%d|%99[^|]|%d|%d",
                   &id, oldDescription, &total, &current) == 4 &&
            id == itemNumber) {
            found = 1;

            printf("Karon nga description: %s\n", oldDescription);
            readText("Bag ong description: ", newDescription, TEXT_SIZE);

            newTotal = readInt("Bag ong total count: ", 0, INT_MAX);
            newCurrent = readInt("Bag ong current count: ", 0, newTotal);

            fprintf(tempFile, "%d|%s|%d|%d\n",
                    id, newDescription, newTotal, newCurrent);
        } else {
            /* Kopyahon ang ubang item nga wala gi utro. */
            fputs(line, tempFile);
        }
    }

    fclose(file);
    fclose(tempFile);

    if (!found) {
        remove("items.tmp");
        printf("Wala nakita ang maong item number.\n");
        return 1;
    }

    /* Ilisan ang daang file sa updated nga temporary file. */
    remove("items.txt");

    if (rename("items.tmp", "items.txt") != 0) {
        printf("Na update ang temporary file apan napakyas ang pag ilis sa items.txt.\n");
        return 1;
    }

    printf("Human na na update ang item.\n");
    return 0;}
