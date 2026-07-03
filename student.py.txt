students = {}

while True:
    print("\n----- Student Management System -----")
    print("1. Add Student")
    print("2. View Students")
    print("3. Search Student")
    print("4. Delete Student")
    print("5. Exit")

    choice = input("Enter your choice: ")

    if choice == "1":
        roll = input("Enter Roll No: ")
        name = input("Enter Name: ")
        marks = input("Enter Marks: ")

        students[roll] = {
            "Name": name,
            "Marks": marks
        }

        print("Student Added Successfully!")

    elif choice == "2":
        if len(students) == 0:
            print("No student data found")
        else:
            for roll, details in students.items():
                print("Roll:", roll)
                print("Name:", details["Name"])
                print("Marks:", details["Marks"])

    elif choice == "3":
        roll = input("Enter Roll No to search: ")

        if roll in students:
            print("Name:", students[roll]["Name"])
            print("Marks:", students[roll]["Marks"])
        else:
            print("Student not found")

    elif choice == "4":
        roll = input("Enter Roll No to delete: ")

        if roll in students:
            del students[roll]
            print("Student Deleted")
        else:
            print("Student not found")

    elif choice == "5":
        print("Program Ended")
        break

    else:
        print("Invalid Choice")