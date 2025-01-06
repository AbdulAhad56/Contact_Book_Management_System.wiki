Welcome to the Contact_Book_Management_System wiki!
# Contact Book Management System

## Project Overview
The **Contact Book Management System** is a C++ application designed to manage a collection of contacts. It allows users to perform basic operations such as adding, editing, deleting, and searching for contacts, along with advanced features like creating and restoring backups. The system is built using **Data Structures and Algorithms (DSA)** concepts like arrays and linked lists for efficient contact management.

## Features
- **Add Contact:** Add a new contact with details like name, phone number, and email.
- **Edit Contact:** Modify existing contact details.
- **Delete Contact:** Remove a contact from the system.
- **Search Contact:** Search for a contact by name or other attributes.
- **Display All Contacts:** View all stored contacts in the contact book.
- **Delete All Contacts:** Remove all contacts from the system.
- **Create Backup:** Backup the contact book data for future restoration.
- **Restore from Backup:** Restore contacts from a previously created backup.

## Installation Guide
Follow these steps to set up and run the Contact Book Management System:

1. **Clone the Repository:**

2. **Install a C++ Compiler:**
- You can use GCC, Dev C++, or any C++ compiler of your choice.

3. **Compile the Program:**
- Open your terminal or IDE and run the following command to compile the program:
  ```
  g++ main.cpp -o ContactBook
  ```

4. **Run the Program:**
- After compiling, execute the following command to run the program:
  ```
  ./ContactBook
  ```

## Usage
Once the program is running, you will be presented with a menu of options:

1. **Add a New Contact:** Choose option 1 to add a contact.
2. **Edit an Existing Contact:** Select option 2 to edit contact details.
3. **Delete a Contact:** Use option 3 to remove a contact.
4. **Search for a Contact:** Option 4 allows you to search for contacts.
5. **Display All Contacts:** View all saved contacts with option 5.
6. **Delete All Contacts:** Use option 6 to clear the contact book.
7. **Create a Backup:** Choose option 7 to create a backup of the contacts.
8. **Restore from Backup:** Option 8 allows you to restore contacts from a backup file.
9. **Exit the Program:** Select option 9 to exit.

## Data Structures and Algorithms Used
- **Arrays and Linked Lists:** The contacts are stored in arrays and linked lists, allowing efficient insertion and deletion.
- **Search Algorithm:** Linear search is used for finding contacts by name or other attributes.
- **File Handling:** The program uses file handling techniques to persist contact data, ensuring that it remains available even after the program closes.
- **Backup and Restore:** Contact data can be backed up and restored using file I/O operations.

## Contributing
We welcome contributions! To contribute to this project, please follow these steps:

1. **Fork the Repository:** Click on the "Fork" button at the top-right of the page.
2. **Make Your Changes:** Clone your fork and make changes in your local environment.
3. **Submit a Pull Request:** Push your changes to your fork and submit a pull request.

Please ensure that your code adheres to the project's coding style, and that it has been tested before submitting.

## License
This project is licensed under the **Apache License**. See the https://www.apache.org/licenses/LICENSE-2.0 (License) file for more details.

## FAQ
1. **How do I search for a contact?**
- Use option 4 in the menu and enter the contact’s name or details to search.

2. **What happens if I delete all contacts?**
- All contact records will be erased from the system.

3. **Can I restore deleted contacts?**
- Yes, you can restore deleted contacts using a backup file.

## Acknowledgements
- Special thanks to Wafa Abbas and Muhammad Zaman
[Proposal_ Contact Book Management System.pdf](https://github.com/user-attachments/files/18323560/Proposal_.Contact.Book.Management.System.pdf)
 for providing useful insights on C++ syntax and libraries.
- Thanks to contributors who helped improve the functionality of the project.
