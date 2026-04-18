# My-First-Cpp-Projects
Foundational C++ projects developed during my 9th &amp; 10th grade (Matric). This repo showcases my early journey into logic building, algorithms, and problem-solving. It serves as the base for my transition into ICS and my future career in Cyber Security. Expert mindset since day one.
#include <iostream>
#include <vector>
#include <string>
#include <fstream>
#include <sstream>

using namespace std;

struct Student {
    int id;
    string name;
    int age;
    string course;
};

// Global Vector to store data
vector<Student> database;

// Function to Load Data from File at Start
void loadFromFile() {
    ifstream inFile("database.txt");
    if (!inFile) return; // Agar file nahi hai to skip karein

    string line;
    while (getline(inFile, line)) {
        stringstream ss(line);
        string idStr, name, ageStr, course;
        
        getline(ss, idStr, ',');
        getline(ss, name, ',');
        getline(ss, ageStr, ',');
        getline(ss, course, ',');

        if (!idStr.empty()) {
            database.push_back({stoi(idStr), name, stoi(ageStr), course});
        }
    }
    inFile.close();
    cout << "\n[!] Previous data loaded successfully!";
}

// Function to Save Data
void saveToFile() {
    ofstream outFile("database.txt");
    for (const auto& s : database) {
        outFile << s.id << "," << s.name << "," << s.age << "," << s.course << "\n";
    }
    outFile.close();
}

void showMenu() {
    cout << "\n======================================";
    cout << "\n [ ADVANCED CYBER-STUDENT SYSTEM ]";
    cout << "\n======================================";
    cout << "\n1. Add Record (Unique ID)";
    cout << "\n2. View All Records";
    cout << "\n3. Search Student";
    cout << "\n4. Delete Record";
    cout << "\n5. Edit Record";
    cout << "\n6. Save & Exit";
    cout << "\n--------------------------------------";
    cout << "\nEnter Choice: ";
}

int main() {
    loadFromFile(); // Pehle purana data load karega
    int choice;

    while (true) {
        showMenu();
        cin >> choice;

        if (choice == 1) { // ADD RECORD
            int tempId;
            cout << "Enter Unique ID: "; 
            cin >> tempId;
            
            bool duplicate = false;
            for(auto &s : database) {
                if(s.id == tempId) {
                    duplicate = true;
                    break;
                }
            }

            if(duplicate) {
                cout << "\n[X] Error: ID already exists!";
            } else {
                Student s;
                s.id = tempId;
                cout << "Enter Name: "; 
                cin.ignore(); 
                getline(cin, s.name);
                cout << "Enter Age: "; 
                cin >> s.age;
                cout << "Enter Course: "; 
                cin.ignore(); 
                getline(cin, s.course);
                database.push_back(s);
                saveToFile(); // Foran save karega
                cout << "\n[!] Record Added & Saved!";
            }
        } 
        else if (choice == 2) { // VIEW ALL
            if (database.empty()) {
                cout << "\n[!] Database is empty! Add some records first.";
            } else {
                cout << "\n--- Current Database ---";
                for (const auto& s : database) {
                    cout << "\n╔════════════════════════════════════════";
                    cout << "\n║ ID: " << s.id << " | Name: " << s.name;
                    cout << "\n║ Age: " << s.age << " | Course: " << s.course;
                    cout << "\n╚════════════════════════════════════════";
                }
            }
        }
        else if (choice == 3) { // SEARCH - NOW IMPLEMENTED!
            int searchId;
            cout << "Enter ID to Search: "; 
            cin >> searchId;
            
            bool found = false;
            for (const auto& s : database) {
                if (s.id == searchId) {
                    cout << "\n[✓] Record Found!";
                    cout << "\n╔════════════════════════════════════════";
                    cout << "\n║ ID: " << s.id;
                    cout << "\n║ Name: " << s.name;
                    cout << "\n║ Age: " << s.age;
                    cout << "\n║ Course: " << s.course;
                    cout << "\n╚════════════════════════════════════════";
                    found = true;
                    break;
                }
            }
            if (!found) {
                cout << "\n[X] Error: Student with ID " << searchId << " not found!";
            }
        }
        else if (choice == 4) { // DELETE
            int delId;
            cout << "Enter ID to Delete: "; 
            cin >> delId;
            
            bool found = false;
            for (int i = 0; i < database.size(); i++) {
                if (database[i].id == delId) {
                    cout << "\n[!] Deleting: " << database[i].name;
                    database.erase(database.begin() + i);
                    saveToFile();
                    cout << "\n[-] Record Deleted Successfully!";
                    found = true;
                    break;
                }
            }
            if (!found) {
                cout << "\n[X] Error: Student ID " << delId << " not found!";
            }
        }
        else if (choice == 5) { // EDIT - NOW COMPLETE!
            int editId;
            cout << "Enter ID to Edit: "; 
            cin >> editId;
            
            bool found = false;
            for (auto &s : database) {
                if (s.id == editId) {
                    cout << "\n--- Current Data ---";
                    cout << "\nName: " << s.name << " | Age: " << s.age << " | Course: " << s.course;
                    cout << "\n--- Enter New Data ---";
                    cout << "\nEnter New Name: "; 
                    cin.ignore(); 
                    getline(cin, s.name);
                    cout << "Enter New Age: "; 
                    cin >> s.age;
                    cout << "Enter New Course: "; 
                    cin.ignore(); 
                    getline(cin, s.course);
                    saveToFile();
                    cout << "\n[*] Record Updated Successfully!";
                    found = true;
                    break;
                }
            }
            if (!found) {
                cout << "\n[X] Error: Student ID " << editId << " not found!";
            }
        }
        else if (choice == 6) { // EXIT
            saveToFile();
            cout << "\n[!] All data saved. System Exited Safely.\n";
            break;
        }
        else {
            cout << "\n[X] Invalid Choice! Please select 1-6.";
        }
    }
    return 0;
}
