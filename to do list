

todo_list = []

while True:
    print("\n------ TO-DO LIST ------")
    print("1. Add Task")
    print("2. View Tasks")
    print("3. Update Task")
    print("4. Delete Task")
    print("5. Mark Task as Completed")
    print("6. Exit")

    choice = input("Enter your choice: ")

    if choice == "1":
        task = input("Enter a new task: ")
        todo_list.append([task, "Pending"])
        print("Task added successfully!")

    elif choice == "2":
        if not todo_list:
            print("Your to-do list is empty.")
        else:
            print("\nYour Tasks:")
            count = 1
            for task in todo_list:
                print(count, ".", task[0], "-", task[1])
                count += 1

    elif choice == "3":
        if not todo_list:
            print("No tasks available.")
        else:
            print("\nSelect the task to update:")
            for i in range(len(todo_list)):
                print(i + 1, ".", todo_list[i][0])

            num = int(input("Enter task number: "))

            if 1 <= num <= len(todo_list):
                new_task = input("Enter the updated task: ")
                todo_list[num - 1][0] = new_task
                print("Task updated.")
            else:
                print("Invalid task number.")

    elif choice == "4":
        if not todo_list:
            print("No tasks to delete.")
        else:
            print("\nSelect the task to delete:")
            for i in range(len(todo_list)):
                print(i + 1, ".", todo_list[i][0])

            num = int(input("Enter task number: "))

            if 1 <= num <= len(todo_list):
                print("Deleted:", todo_list[num - 1][0])
                todo_list.pop(num - 1)
            else:
                print("Invalid task number.")

    elif choice == "5":
        if not todo_list:
            print("No tasks available.")
        else:
            print("\nSelect the completed task:")
            for i in range(len(todo_list)):
                print(i + 1, ".", todo_list[i][0], "-", todo_list[i][1])

            num = int(input("Enter task number: "))

            if 1 <= num <= len(todo_list):
                todo_list[num - 1][1] = "Completed"
                print("Task marked as completed.")
            else:
                print("Invalid task number.")

    elif choice == "6":
        print("Thank you for using the To-Do List Program!")
        break

    else:
        print("Please enter a valid choice.")