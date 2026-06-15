#include <iostream>
#include <fstream>
#include <vector>
using namespace std;

class Book
{
public:
    int id;
    string title;
    string author;
    bool issued;

    void addBook()
    {
        cout << "Enter Book ID: ";
        cin >> id;

        cout << "Enter Title: ";
        cin >> title;

        cout << "Enter Author: ";
        cin >> author;

        issued = false;
    }

    void display()
    {
        cout << "\nBook ID: " << id;
        cout << "\nTitle: " << title;
        cout << "\nAuthor: " << author;

        if(issued)
            cout << "\nStatus: Issued\n";
        else
            cout << "\nStatus: Available\n";
    }
};


class Library
{
    vector<Book> books;

public:

    void addBook()
    {
        Book b;
        b.addBook();
        books.push_back(b);

        cout << "Book Added Successfully\n";
    }


    void searchBook()
    {
        string name;

        cout<<"Enter book title to search: ";
        cin>>name;

        for(Book b: books)
        {
            if(b.title == name)
            {
                b.display();
                return;
            }
        }

        cout<<"Book not found\n";
    }


    void issueBook()
    {
        int id;

        cout<<"Enter Book ID: ";
        cin>>id;

        for(Book &b: books)
        {
            if(b.id == id)
            {
                if(!b.issued)
                {
                    b.issued=true;
                    cout<<"Book Issued Successfully\n";
                }
                else
                {
                    cout<<"Book already issued\n";
                }
                return;
            }
        }

        cout<<"Book not found\n";
    }


    void returnBook()
    {
        int id;

        cout<<"Enter Book ID: ";
        cin>>id;


        for(Book &b: books)
        {
            if(b.id==id)
            {
                b.issued=false;
                cout<<"Book Returned Successfully\n";
                return;
            }
        }

        cout<<"Book not found\n";
    }


    void displayBooks()
    {
        for(Book b: books)
        {
            b.display();
        }
    }
};



int main()
{
    Library lib;

    int choice;


    do
    {

        cout<<"\n===== Library Management System =====";
        cout<<"\n1. Add Book";
        cout<<"\n2. Display Books";
        cout<<"\n3. Search Book";
        cout<<"\n4. Issue Book";
        cout<<"\n5. Return Book";
        cout<<"\n6. Exit";

        cout<<"\nEnter choice: ";
        cin>>choice;


        switch(choice)
        {
            case 1:
                lib.addBook();
                break;

            case 2:
                lib.displayBooks();
                break;

            case 3:
                lib.searchBook();
                break;

            case 4:
                lib.issueBook();
                break;

            case 5:
                lib.returnBook();
                break;

            case 6:
                cout<<"Thank You";
                break;

            default:
                cout<<"Invalid Choice";
        }

    }while(choice!=6);


    return 0;
}
