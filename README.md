# Codsoft_PY_02
# Simple To-Do List Application

todo_list = []

def show_menu():
    print("\n===== TO-DO LIST MENU =====")
    print("1. Add Task")
    print("2. View Tasks")
    print("3. Update Task")
    print("4. Mark Task as Completed")
    print("5. Delete Task")
    print("6. Exit")

def add_task():
    task = input("Enter a new task: ")
    todo_list.append({"task": task, "completed": False})
    print("Task added successfully!")

def view_tasks():
    if not todo_list:
        print("No tasks available.")
    else:
        print("\nYour To-Do List:")
        for i, item in enumerate(todo_list, start=1):
            status = "✓ Completed" if item["completed"] else "✗ Pending"
            print(f"{i}. {item['task']} - {status}")

def update_task():
    view_tasks()
    if todo_list:
        try:
            task_no = int(input("Enter task number to update: "))
            if 1 <= task_no <= len(todo_list):
                new_task = input("Enter updated task: ")
                todo_list[task_no - 1]["task"] = new_task
                print("Task updated successfully!")
            else:
                print("Invalid task number.")
        except ValueError:
            print("Please enter a valid number.")

def complete_task():
    view_tasks()
    if todo_list:
        try:
            task_no = int(input("Enter task number to mark as completed: "))
            if 1 <= task_no <= len(todo_list):
                todo_list[task_no - 1]["completed"] = True
                print("Task marked as completed!")
            else:
                print("Invalid task number.")
        except ValueError:
            print("Please enter a valid number.")

def delete_task():
    view_tasks()
    if todo_list:
        try:
            task_no = int(input("Enter task number to delete: "))
            if 1 <= task_no <= len(todo_list):
                removed = todo_list.pop(task_no - 1)
                print(f"Task '{removed['task']}' deleted successfully!")
            else:
                print("Invalid task number.")
        except ValueError:
            print("Please enter a valid number.")

# Main Program
while True:
    show_menu()
    choice = input("Enter your choice (1-6): ")

    if choice == "1":
        add_task()
    elif choice == "2":
        view_tasks()
    elif choice == "3":
        update_task()
    elif choice == "4":
        complete_task()
    elif choice == "5":
        delete_task()
    elif choice == "6":
        print("Thank you for using the To-Do List Application!")
        break
    else:
        print("Invalid choice! Please try again.")
