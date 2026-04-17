# Student-Management-System
student-management-system JSON-based CRUD application for managing student records, computing GPA, and generating academic reports.

import json
import os

# =========================================
# CONFIGURATION
# =========================================

DATA_FILE = "students.json"


# =========================================
# STORAGE LAYER
# =========================================

def load_data():
    if not os.path.exists(DATA_FILE):
        return {}
    with open(DATA_FILE, "r", encoding="utf-8") as f:
        return json.load(f)


def save_data(data):
    with open(DATA_FILE, "w", encoding="utf-8") as f:
        json.dump(data, f, indent=4, ensure_ascii=False)


# =========================================
# CORE LOGIC
# =========================================

def add_student(data):
    student_id = input("Student ID: ").strip()
    name = input("Name: ").strip()

    if student_id in data:
        print("Student already exists")
        return

    data[student_id] = {
        "name": name,
        "grades": []
    }


def add_grade(data):
    student_id = input("Student ID: ").strip()

    if student_id not in data:
        print("Student not found")
        return

    try:
        grade = float(input("Enter grade: "))
    except ValueError:
        print("Invalid grade")
        return

    data[student_id]["grades"].append(grade)


def calculate_average(grades):
    if not grades:
        return 0
    return sum(grades) / len(grades)


def classify(avg):
    if avg >= 85:
        return "A"
    elif avg >= 70:
        return "B"
    elif avg >= 50:
        return "C"
    else:
        return "F"


def show_students(data):
    if not data:
        print("No students")
        return

    for sid, info in data.items():
        avg = calculate_average(info["grades"])
        grade_class = classify(avg)

        print("-" * 40)
        print("ID:", sid)
        print("Name:", info["name"])
        print("Grades:", info["grades"])
        print("Average:", round(avg, 2))
        print("Class:", grade_class)


# =========================================
# INPUT LOOP
# =========================================

def menu():
    print("""
1. Add student
2. Add grade
3. Show students
4. Save & Exit
""")


def main():
    data = load_data()

    while True:
        menu()
        choice = input("Choice: ").strip()

        if choice == "1":
            add_student(data)

        elif choice == "2":
            add_grade(data)

        elif choice == "3":
            show_students(data)

        elif choice == "4":
            save_data(data)
            break

        else:
            print("Invalid choice")


if __name__ == "__main__":
    main()
