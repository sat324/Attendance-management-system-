#include <stdio.h>
#include <stdlib.h>

struct Student {
    int roll;
    char name[50];
    char status;   // P = Present, A = Absent
};

void markAttendance() {
    struct Student s;
    FILE *fp = fopen("attendance.txt", "a");

    if (fp == NULL) {
        printf("File error!\n");
        return;
    }

    printf("\nEnter Roll Number: ");
    scanf("%d", &s.roll);
    printf("Enter Name: ");
    scanf(" %[^\n]", s.name);
    printf("Enter Attendance (P/A): ");
    scanf(" %c", &s.status);

    fprintf(fp, "%d %s %c\n", s.roll, s.name, s.status);
    fclose(fp);

    printf("\nAttendance marked successfully!\n");
}

void displayAttendance() {
    struct Student s;
    FILE *fp = fopen("attendance.txt", "r");

    if (fp == NULL) {
        printf("\nNo attendance records found!\n");
        return;
    }

    printf("\nRoll\tName\t\tStatus\n");
    printf("--------------------------------\n");

    while (fscanf(fp, "%d %s %c", &s.roll, s.name, &s.status) != EOF) {
        printf("%d\t%-15s\t%c\n", s.roll, s.name, s.status);
    }

    fclose(fp);
}

int main() {
    int choice;

    do {
        printf("\n===== Attendance Management System =====");
        printf("\n1. Mark Attendance");
        printf("\n2. Display Attendance");
        printf("\n3. Exit");
        printf("\nEnter your choice: ");
        scanf("%d", &choice);

        switch (choice) {
            case 1:
                markAttendance();
                break;
            case 2:
                displayAttendance();
                break;
            case 3:
                printf("\nExiting program...\n");
                break;
            default:
                printf("\nInvalid choice! Try again.\n");
        }
    } while (choice != 3);

    return 0;
}# Attendance-management-system-
Attendance management system in c 
