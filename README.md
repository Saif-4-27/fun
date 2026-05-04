#include <iostream>
using namespace std;

struct Student {
    int id;
    string name;
    float grade;
};

Student students[100];
int countStudents = 0;

// ➕ إضافة طالب
void addStudent() {
    cout << "\nEnter Student ID: ";
    cin >> students[countStudents].id;

    cout << "Enter Student Name: ";
    cin >> students[countStudents].name;

    cout << "Enter Student Grade: ";
    cin >> students[countStudents].grade;

    countStudents++;
    cout << "Student added successfully!\n";
}

// 📋 عرض الطلاب
void displayStudents() {
    if (countStudents == 0) {
        cout << "\nNo students found.\n";
        return;
    }

    cout << "\n--- Student List ---\n";
    for (int i = 0; i < countStudents; i++) {
        cout << "ID: " << students[i].id << endl;
        cout << "Name: " << students[i].name << endl;
        cout << "Grade: " << students[i].grade << endl;
        cout << "----------------------\n";
    }
}

// 🔍 البحث عن طالب
void searchStudent() {
    int id;
    cout << "\nEnter Student ID to search: ";
    cin >> id;

    for (int i = 0; i < countStudents; i++) {
        if (students[i].id == id) {
            cout << "\nStudent Found:\n";
            cout << "Name: " << students[i].name << endl;
            cout << "Grade: " << students[i].grade << endl;
            return;
        }
    }

    cout << "Student not found.\n";
}

// ❌ حذف طالب
void deleteStudent() {
    int id;
    cout << "\nEnter Student ID to delete: ";
    cin >> id;

    for (int i = 0; i < countStudents; i++) {
        if (students[i].id == id) {
            for (int j = i; j < countStudents - 1; j++) {
                students[j] = students[j + 1];
            }
            countStudents--;
            cout << "Student deleted successfully!\n";
            return;
        }
    }

    cout << "Student not found.\n";
}

// 🧠 القائمة الرئيسية
int main() {
    int choice;

    do {
        cout << "\n===== Student Management System =====\n";
        cout << "1. Add Student\n";
        cout << "2. Display Students\n";
        cout << "3. Search Student\n";
        cout << "4. Delete Student\n";
        cout << "5. Exit\n";
        cout << "Enter your choice: ";
        cin >> choice;

        switch (choice) {
            case 1: addStudent(); break;
            case 2: displayStudents(); break;
            case 3: searchStudent(); break;
            case 4: deleteStudent(); break;
            case 5: cout << "Goodbye!\n"; break;
            default: cout << "Invalid choice!\n";
        }

    } while (choice != 5);

    return 0;
}
