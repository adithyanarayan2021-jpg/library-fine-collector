/*
 * Library Fine Collector (Final Version)
 * Course : C Programming (DCSE0151)
 * Author : Aditya Narayan
 *
 * The program takes the member ID and the days each book was kept,
 * calculates the fine, prints a receipt and saves every record in a file.
 *
 * Fine rule: 14 days free | Rs.2 per day for the first 7 late days |
 *            Rs.5 per day after that.
 *
 * Topics used: if-else, loops, functions, recursion, pointers,
 *              structures, dynamic memory allocation and file handling.
 */

#include <stdio.h>
#include <stdlib.h>     /* malloc, realloc, free */

/* Module 4: a structure keeps all the details of one member together */
typedef struct
{
    int memberId;
    int books;
    int lateBooks;
    int totalFine;
} Member;

/* Module 3: recursion - fine for a number of late days.
   First 7 late days cost Rs.2 each, after that Rs.5 each. */
int fineForLateDays(int lateDays)
{
    if (lateDays == 0)
        return 0;
    if (lateDays <= 7)
        return fineForLateDays(lateDays - 1) + 2;
    else
        return fineForLateDays(lateDays - 1) + 5;
}

/* returns how many days the book is late (0 if it is on time) */
int findLateDays(int daysKept, int allowedDays)
{
    if (daysKept <= allowedDays)
        return 0;
    else
        return daysKept - allowedDays;
}

/* keeps asking until the user enters a number that is at least 1 */
int readPositive(char message[])
{
    int value;

    printf("%s", message);
    scanf("%d", &value);
    while (value < 1)
    {
        printf("Invalid! Enter at least 1: ");
        scanf("%d", &value);
    }
    return value;
}

/* Module 3: pointers - changes totalFine and lateBooks of the caller */
void updateTotals(int *totalFine, int *lateBooks, int fine, int lateDays)
{
    *totalFine = *totalFine + fine;
    if (lateDays > 0)
        *lateBooks = *lateBooks + 1;
}

/* takes the details of one member and returns them in a structure */
Member processMember(int allowedDays)
{
    Member m;
    int i, daysKept, lateDays, fine;

    m.totalFine = 0;
    m.lateBooks = 0;

    m.memberId = readPositive("\nEnter Member ID: ");
    m.books = readPositive("Number of books returned: ");

    for (i = 1; i <= m.books; i++)
    {
        printf("Book %d - ", i);
        daysKept = readPositive("days kept: ");

        lateDays = findLateDays(daysKept, allowedDays);
        fine = fineForLateDays(lateDays);

        if (lateDays == 0)
            printf("  Returned on time. Fine = Rs.0\n");
        else
            printf("  Late by %d day(s). Fine = Rs.%d\n", lateDays, fine);

        updateTotals(&m.totalFine, &m.lateBooks, fine, lateDays);
    }
    return m;
}

/* prints the receipt of one member */
void printReceipt(Member m)
{
    printf("\n--- Receipt ---\n");
    printf("Member ID   : %d\n", m.memberId);
    printf("Books       : %d (late: %d)\n", m.books, m.lateBooks);
    printf("Total Fine  : Rs.%d\n", m.totalFine);
}

/* Module 5: file handling - adds the record at the end of the file */
void saveRecord(Member m)
{
    FILE *fp;

    fp = fopen("fine_records.txt", "a");
    if (fp == NULL)
    {
        printf("Could not open the file!\n");
        return;
    }
    fprintf(fp, "%d %d %d %d\n", m.memberId, m.books, m.lateBooks, m.totalFine);
    fclose(fp);
}

/* Module 5: file handling - reads all saved records and prints them */
void showSavedRecords()
{
    FILE *fp;
    Member m;
    int count = 0, grandTotal = 0;

    fp = fopen("fine_records.txt", "r");
    if (fp == NULL)
    {
        printf("No saved records yet.\n");
        return;
    }

    printf("\n===== ALL SAVED RECORDS =====\n");
    printf("ID    Books  Late  Fine\n");
    while (fscanf(fp, "%d %d %d %d", &m.memberId, &m.books, &m.lateBooks, &m.totalFine) == 4)
    {
        printf("%-5d %-6d %-5d Rs.%d\n", m.memberId, m.books, m.lateBooks, m.totalFine);
        count++;
        grandTotal = grandTotal + m.totalFine;
    }
    fclose(fp);

    printf("Records: %d | Total fine collected: Rs.%d\n", count, grandTotal);
}

int main()
{
    Member m;
    Member *list, *temp;        /* dynamic list of today's members */
    int count = 0, todayTotal = 0, i;
    int allowedDays = 14;       /* free borrowing period */
    char again;

    printf("===== LIBRARY FINE COLLECTOR =====\n");
    printf("Free: 14 days | Rs.2/day (first 7 late days) | Rs.5/day after\n");

    /* Module 5: dynamic memory - space for one member to start with */
    list = (Member *) malloc(sizeof(Member));
    if (list == NULL)
    {
        printf("Memory not available!\n");
        return 1;
    }

    do {
        m = processMember(allowedDays);
        printReceipt(m);
        saveRecord(m);

        list[count] = m;
        count++;
        todayTotal = todayTotal + m.totalFine;

        printf("\nProcess another member? (y/n): ");
        scanf(" %c", &again);

        if (again == 'y' || again == 'Y')
        {
            /* make the list bigger by one member */
            temp = (Member *) realloc(list, (count + 1) * sizeof(Member));
            if (temp == NULL)
            {
                printf("Memory not available! Stopping.\n");
                again = 'n';
            }
            else
                list = temp;
        }
    } while (again == 'y' || again == 'Y');

    printf("\n===== TODAY'S SUMMARY =====\n");
    for (i = 0; i < count; i++)
        printf("Member %d : Rs.%d\n", list[i].memberId, list[i].totalFine);
    printf("Members served : %d\n", count);
    printf("Fine collected : Rs.%d\n", todayTotal);

    showSavedRecords();

    free(list);                 /* give the memory back */
    printf("Thank you!\n");
    return 0;
}
