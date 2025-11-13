# My-Queue-Class

🧱 clsMyQueue — A Custom C++ Queue Class Using Doubly Linked List
===============================================================

A lightweight, template-based queue implementation in C++ built on top of a custom doubly linked list.
Designed for learning, practicing data structures, and building extendable queue-based systems.

---------------------------------------------------------------
📖 Overview
---------------------------------------------------------------
clsMyQueue<T> is a generic queue class that provides First-In-First-Out (FIFO) behavior with additional flexibility.
It uses a custom clsDblLinkedList<T> internally to store and manage elements efficiently.

This project is perfect for:
- Learning C++ templates and OOP.
- Understanding linked list and queue internals.
- Building your own data structure library.

---------------------------------------------------------------
🧩 Features
---------------------------------------------------------------
✅ Basic Queue Operations
- push(T item): Add an element to the back.
- pop(): Remove the front element.
- front() / back(): Access the first and last elements.

✅ Extended Functionalities
- Reverse(): Reverse the entire queue.
- InsertAtFront() / InsertAtBack(): Flexible insertions.
- InsertAfter(index, value): Insert in the middle.
- UpdateItem(index, value): Modify specific items.
- Clear(): Remove all elements.

✅ Utilities
- Print(): Display queue contents.
- Size(): Get current queue size.
- IsEmpty(): Check if queue is empty.
- GetItem(index): Access element by index.

---------------------------------------------------------------
🧠 Design Highlights
---------------------------------------------------------------
- Template-Based: Works with any data type (int, string, custom classes, etc.).
- Composition-Oriented: Uses clsDblLinkedList<T> internally.
- Clean and Expandable: Easy to extend (sorting, searching, filtering, etc.).
- Memory-Safe: Proper object-oriented memory management using encapsulation.

---------------------------------------------------------------
🧰 Dependencies
---------------------------------------------------------------
This project depends on:
- clsDblLinkedList.h — your custom doubly linked list header file.
- Standard C++ headers: <iostream> and <string>.

Make sure both files are included in your project directory.

---------------------------------------------------------------
📂 File Structure
---------------------------------------------------------------
📁 ProjectFolder
│
├── clsDblLinkedList.h       # Internal doubly linked list class
├── clsMyQueue.h             # The queue class (this file)
└── main.cpp                 # Example or test file

---------------------------------------------------------------
⚙️ Example Implementation
---------------------------------------------------------------

#include <iostream>
#include "clsMyQueue.h"
using namespace std;

int main()
{
    clsMyQueue<int> q;

    cout << "Adding elements 10, 20, 30..." << endl;
    q.push(10);
    q.push(20);
    q.push(30);

    cout << "Queue contents: ";
    q.Print();

    cout << "\nFront element: " << q.front();
    cout << "\nBack element: " << q.back();

    cout << "\n\nAfter popping one element...";
    q.pop();

    cout << "\nQueue contents: ";
    q.Print();

    cout << "\nSize: " << q.Size();

    cout << "\n\nReversing queue..." << endl;
    q.Reverse();

    cout << "Queue contents after reverse: ";
    q.Print();

    cout << "\nInserting 5 at front and 40 at back..." << endl;
    q.InsertAtFront(5);
    q.InsertAtBack(40);

    cout << "Queue contents: ";
    q.Print();

    cout << "\nUpdating index 1 with 15..." << endl;
    q.UpdateItem(1, 15);
    q.Print();

    cout << "\nInserting 25 after index 2..." << endl;
    q.InsertAfter(2, 25);
    q.Print();

    cout << "\nClearing queue..." << endl;
    q.Clear();
    cout << "Queue is empty? " << (q.IsEmpty() ? "Yes" : "No") << endl;

    return 0;
}

---------------------------------------------------------------
🖥️ Expected Output Example
---------------------------------------------------------------
Adding elements 10, 20, 30...
Queue contents: [10] [20] [30]

Front element: 10
Back element: 30

After popping one element...
Queue contents: [20] [30]
Size: 2

Reversing queue...
Queue contents after reverse: [30] [20]

Inserting 5 at front and 40 at back...
Queue contents: [5] [30] [20] [40]

Updating index 1 with 15...
Queue contents: [5] [15] [20] [40]

Inserting 25 after index 2...
Queue contents: [5] [15] [20] [25] [40]

Clearing queue...
Queue is empty? Yes

---------------------------------------------------------------
🚀 How to Compile
---------------------------------------------------------------
g++ main.cpp -o MyQueueApp
./MyQueueApp

Make sure clsDblLinkedList.h and clsMyQueue.h are in the same directory as main.cpp.

---------------------------------------------------------------
🧪 Future Improvements
---------------------------------------------------------------
- Add maximum capacity for circular queue behavior.
- Implement priority-based queue.
- Add safe peek and exception handling.
- Enable serialization/deserialization (save/load queue to file).
- Add search and remove by value.
- Support iterator compatibility for range-based loops.
- Provide statistics (number of operations, size history, etc.).

---------------------------------------------------------------
🧑‍💻 Author
---------------------------------------------------------------
Created by: [https://github.com/Faresincode]
Language: C++
License: MIT

---------------------------------------------------------------
📜 License
---------------------------------------------------------------
MIT License

Copyright (c) [Year] [Your Name]

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is furnished
to do so, subject to the following conditions:

[... full MIT license text ...]

---------------------------------------------------------------
🌟 Support
---------------------------------------------------------------
If you find this project useful:
⭐ Star the repository on GitHub.
🐛 Report issues or suggest features via the Issues tab.
🤝 Feel free to fork and contribute improvements.

---------------------------------------------------------------
🎯 Final Note
---------------------------------------------------------------
This project was built for learning and demonstration.
If you’re studying data structures, this class is a solid foundation for understanding how queues work internally — not just how to use them.

Happy Coding! 💻🔥
