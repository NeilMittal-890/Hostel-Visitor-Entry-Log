# Hostel-Visitor-Entry-Log

#include <iostream>
#include <fstream>
#include <string>
#include <stdexcept>
using namespace std;

class VsitException : public runtime_error {
public:
    VsitException(string msg) : runtime_error(msg) {
    }
};

class Student {
public:
    string name;

    Student(string n) {
        name = n;
    }

    static bool searchStudent(string studentName) {
        ifstream file("student.txt");
        string line;

        if (!file)
            throw VsitException("Student file not found!");

        while (getline(file, line)) {
            if (line == studentName) {
                file.close();
                return true;
            }
        }

        file.close();
        return false;
    }
};

class Visitor {
public:
    string studentName, visitorName, date, time;

    static int totalEntries;

    Visitor(string s, string v, string d, string t) {
        studentName = s;
        visitorName = v;
        date = d;
        time = t;
    }

    bool validTime() {
        if (time.length() != 5 || time[2] != ':')
            return false;

        for (int i = 0; i < 5; i++) {
            if (i != 2 && (time[i] < '0' || time[i] > '9'))
                return false;
        }

        int h = stoi(time.substr(0, 2));
        int m = stoi(time.substr(3, 2));

        if (h > 23 || m > 59)
            return false;

        return time >= "08:00" && time <= "20:00";
    }

    bool validDate() {
        if (date.length() != 10 ||
            date[2] != '-' || date[5] != '-')
            return false;

        for (int i = 0; i < 10; i++) {
            if (i != 2 && i != 5 &&
                (date[i] < '0' || date[i] > '9'))
                return false;
        }

        return true;
    }
};

int Visitor::totalEntries = 0;

class HostelGate {
public:

    HostelGate() {
        ifstream file("entries.txt");
        string line;

        while (getline(file, line)) {
            if (!line.empty())
                Visitor::totalEntries++;
        }

        file.close();
    }

    int countVisitors(string name, string date) {
        ifstream file("entries.txt");
        string line;
        int count = 0;

        while (getline(file, line)) {
            int p1 = line.find('|');
            int p2 = line.find('|', p1 + 1);
            int p3 = line.find('|', p2 + 1);

            if (p1 == -1 || p2 == -1 || p3 == -1)
                continue;

            string savedName = line.substr(0, p1);
            string savedDate = line.substr(p2 + 1, p3 - p2 - 1);

            if (savedName == name && savedDate == date)
                count++;
        }

        file.close();
        return count;
    }

    void addVisitor() {
        string student, visitor, date, time;

        cout << "\nEnter Student Name: ";
        getline(cin, student);

        if (!Student::searchStudent(student))
            throw VsitException("Student not found!");

        Student s(student);

        cout << "\nStudent Found Successfully!";

        cout << "\nEnter Visitor Name: ";
        getline(cin, visitor);

        cout << "Enter Date (DD-MM-YYYY): ";
        getline(cin, date);

        cout << "Enter Time (HH:MM): ";
        getline(cin, time);

        if (visitor.empty())
            throw VsitException("Visitor name cannot be empty!");

        if (student.find('|') != string::npos ||
            visitor.find('|') != string::npos)
            throw VsitException("Invalid character in name!");

        Visitor v(s.name, visitor, date, time);

        if (!v.validDate())
            throw VsitException("Invalid date format!");

        if (!v.validTime())
            throw VsitException(
                "Visiting hours are 08:00 AM to 08:00 PM!"
            );

        if (countVisitors(student, date) >= 5)
            throw VsitException("Daily visitor limit exceeded!");

        ofstream file("entries.txt", ios::app);

        if (!file)
            throw VsitException("Unable to open visitor file!");

        file << v.studentName << "|"
             << v.visitorName << "|"
             << v.date << "|"
             << v.time << endl;

        if (!file)
            throw VsitException("Unable to save visitor record!");

        file.close();

        Visitor::totalEntries++;

        cout << "\nVisitor entry recorded successfully!";
    }

    void showVisitors() {
        string searchDate;

        cout << "\nEnter Date (DD-MM-YYYY): ";
        getline(cin, searchDate);

        Visitor temp("", "", searchDate, "");

        if (!temp.validDate())
            throw VsitException("Invalid date format!");

        ifstream file("entries.txt");

        if (!file) {
            cout << "\nNo visitor records found!";
            return;
        }

        string line;
        bool found = false;

        cout << "\n===== VISITOR RECORDS =====\n";

        while (getline(file, line)) {
            int p1 = line.find('|');
            int p2 = line.find('|', p1 + 1);
            int p3 = line.find('|', p2 + 1);

            if (p1 == -1 || p2 == -1 || p3 == -1)
                continue;

            string student = line.substr(0, p1);
            string visitor = line.substr(p1 + 1, p2 - p1 - 1);
            string date = line.substr(p2 + 1, p3 - p2 - 1);
            string time = line.substr(p3 + 1);

            if (date == searchDate) {
                cout << "\nStudent: " << student;
                cout << "\nVisitor: " << visitor;
                cout << "\nDate: " << date;
                cout << "\nTime: " << time << endl;

                found = true;
            }
        }

        file.close();

        if (!found)
            cout << "\nNo visitors found on this date!";
    }

    void showTotal() {
        cout << "\nTotal Visitor Entries: "
             << Visitor::totalEntries;
    }

    void menu() {
        int choice = 0;

        do {
            cout << "\n\n==============================";
            cout << "\n   HOSTEL VISITOR MANAGEMENT";
            cout << "\n==============================";
            cout << "\n1. Add Visitor";
            cout << "\n2. View Visitors by Date";
            cout << "\n3. View Total Entries";
            cout << "\n4. Exit";
            cout << "\nEnter Choice: ";

            if (!(cin >> choice)) {
                cin.clear();
                cin.ignore(10000, '\n');
                cout << "\nInvalid choice!";
                continue;
            }

            cin.ignore(10000, '\n');

            try {
                switch (choice) {
                    case 1:
                        addVisitor();
                        break;

                    case 2:
                        showVisitors();
                        break;

                    case 3:
                        showTotal();
                        break;

                    case 4:
                        cout << "\nThank you!";
                        break;

                    default:
                        cout << "\nInvalid choice!";
                }
            }
            catch (VsitException& e) {
                cout << "\nERROR: " << e.what();
            }

        } while (choice != 4);
    }
};

int main() {
    try {
        HostelGate h;
        h.menu();
    }
    catch (VsitException& e) {
        cout << "\nERROR: " << e.what();
    }

    return 0;
}
