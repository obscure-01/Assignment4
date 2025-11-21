A Java-based console application designed to digitize and streamline essential library operations, including book management, member registration, transaction handling, and persistent storage. Built using Java File Handling, Collections Framework, and Object-Oriented Programming principles.

🚀 Features
📘 Book Management

Add new books with unique IDs

Track issue status

Search by title, author, or category

Sort books by title (Comparable) and author (Comparator)

👤 Member Management

Register members with unique IDs

Maintain a list of issued book IDs

Store and retrieve data using text files

🔄 Book Transactions

Issue books to members

Return issued books

Validate availability and member records

💾 Persistent Storage

Uses FileReader, FileWriter, BufferedReader, and BufferedWriter

Stores data in:

books.txt

members.txt

Loads records at startup and saves after every change

🧰 Tech Stack

Java 17+

Collections Framework (Map, List, Set)

Comparable & Comparator

Buffered I/O & File Handling

📂 Project Structure
/src
 ├── Book.java
 ├── Member.java
 ├── LibraryManager.java
 └── Main.java

books.txt
members.txt
README.md

▶️ How to Run

Clone the repository:

git clone <repo-url>


Open the project in IntelliJ, VS Code, or Eclipse

Compile and run:

javac Main.java
java Main


Ensure books.txt and members.txt exist in the project directory

📝 Sample Menu
1. Add Book
2. Add Member
3. Issue Book
4. Return Book
5. Search Books
6. Sort Books
7. Exit

🎯 Learning Outcomes

Using Java File Handling for persistent storage

Implementing Collections for dynamic data operations

Using Comparable & Comparator

Building modular, real-world Java applications
