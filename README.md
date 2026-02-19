#include <iostream>
#include <string>
using namespace std;

// Abstract base class
class Person {
protected:
    string id;
    string name;

public:
    Person(string i, string n) {
        id = i;
        name = n;
    }

    string getId() { return id; }
    string getName() { return name; }

    virtual void showDetails() = 0; // pure virtual
};

class Course {
private:
    string code;
    string title;

public:
    Course(string c, string t) {
        code = c;
        title = t;
    }

    string getCode() { return code; }
    string getTitle() { return title; }
};

class Student : public Person {
private:
    Course course;
    double marks;

public:
    Student(string i, string n, Course c, double m)
        : Person(i, n), course(c), marks(m) {}

    void setMarks(double m) { marks = m; }
    double getMarks() { return marks; }

    // Simpler grading system
    string grade() {
        if (marks >= 80) return "Excellent";
        else if (marks >= 60) return "Good";
        else if (marks >= 40) return "Fair";
        else return "Fail";
    }

    void showDetails() override {
        cout << "ID: " << getId() << endl;
        cout << "Name: " << getName() << endl;
        cout << "Course: " << course.getTitle()
             << " (" << course.getCode() << ")" << endl;
        cout << "Marks: " << marks << endl;
        cout << "Grade: " << grade() << endl;
        cout << "-------------------------" << endl;
    }
};

int main() {
    Course c1("CS101", "OOP Principles");
    Course c2("MA201", "Discrete Math");

    // Changed name to Lawi
    Student s1("S001", "Lawi", c1, 85);
    Student s2("S002", "Bob", c2, 45);

    s1.showDetails();
    s2.showDetails();

    return 0;
}
