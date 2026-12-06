
#include <iostream>
#include <fstream>
#include <sstream>
#include <iomanip>
#include <string>
#include <limits>
using namespace std;

struct Booking {
    int id, room, days;
    string name, phone;
    double rate, total;
};

// Check whether a room is already booked
bool isRoomBooked(int room) {
    ifstream file("bookings.txt");
    string line;

    while (getline(file, line)) {
        stringstream ss(line);
        string id, name, phone, roomNo;

        getline(ss, id, '|');
        getline(ss, name, '|');
        getline(ss, phone, '|');
        getline(ss, roomNo, '|');

        if (stoi(roomNo) == room)
            return true;
    }

    return false;
}

// Generate booking ID
int generateID() {
    ifstream file("bookings.txt");
    string line;
    int count = 1000;

    while (getline(file, line))
        count++;

    return count + 1;
}

// Book a room
void bookRoom() {
    Booking b;

    cout << "\nEnter Customer Name: ";
    getline(cin, b.name);

    cout << "Enter Phone Number: ";
    getline(cin, b.phone);

    cout << "Enter Room Number: ";
    cin >> b.room;

    if (b.room <= 0) {
        cout << "Invalid room number!\n";
        return;
    }

    if (isRoomBooked(b.room)) {
        cout << "Sorry! Room is already booked.\n";
        return;
    }

    cout << "Enter Number of Days: ";
    cin >> b.days;

    cout << "Enter Price Per Day: ";
    cin >> b.rate;

    if (b.days <= 0 || b.rate <= 0) {
        cout << "Invalid booking details!\n";
        return;
    }

    b.id = generateID();
    b.total = b.days * b.rate;

    // Store booking in file
    ofstream file("bookings.txt", ios::app);

    file << b.id << "|"
         << b.name << "|"
         << b.phone << "|"
         << b.room << "|"
         << b.days << "|"
         << b.rate << "|"
         << b.total << "\n";

    file.close();

    cout << "\n===== BOOKING CONFIRMED =====\n";
    cout << "Booking ID: " << b.id << endl;
    cout << "Customer: " << b.name << endl;
    cout << "Room Number: " << b.room << endl;
    cout << "Total Bill: Rs. "
         << fixed << setprecision(2) << b.total << endl;
}

// Display all bookings
void viewBookings() {
    ifstream file("bookings.txt");
    string line;
    bool found = false;

    cout << "\n===== ALL BOOKINGS =====\n";

    while (getline(file, line)) {
        stringstream ss(line);
        string field;

        cout << "\n";

        while (getline(ss, field, '|'))
            cout << field << " | ";

        found = true;
    }

    if (!found)
        cout << "No bookings available.\n";

    file.close();
}

// Search booking and display bill
void generateBill() {
    int searchID;
    string line;
    bool found = false;

    cout << "\nEnter Booking ID: ";
    cin >> searchID;

    ifstream file("bookings.txt");

    while (getline(file, line)) {
        stringstream ss(line);
        Booking b;
        string total;

        string id, room, days, rate;

        getline(ss, id, '|');
        getline(ss, b.name, '|');
        getline(ss, b.phone, '|');
        getline(ss, room, '|');
        getline(ss, days, '|');
        getline(ss, rate, '|');
        getline(ss, total, '|');

        if (stoi(id) == searchID) {
            b.id = stoi(id);
            b.room = stoi(room);
            b.days = stoi(days);
            b.rate = stod(rate);
            b.total = stod(total);

            cout << "\n===== HOTEL BILL =====\n";
            cout << "Booking ID: " << b.id << endl;
            cout << "Customer Name: " << b.name << endl;
            cout << "Phone: " << b.phone << endl;
            cout << "Room Number: " << b.room << endl;
            cout << "Days: " << b.days << endl;
            cout << "Price Per Day: Rs. " << b.rate << endl;
            cout << "Total Amount: Rs. "
                 << fixed << setprecision(2)
                 << b.total << endl;

            found = true;
            break;
        }
    }

    if (!found)
        cout << "Booking ID not found!\n";

    file.close();
}

int main() {
    int choice;

    do {
        cout << "\n================================\n";
        cout << "      HOTEL MANAGEMENT SYSTEM\n";
        cout << "================================\n";
        cout << "1. Book a Room\n";
        cout << "2. View All Bookings\n";
        cout << "3. Generate Bill\n";
        cout << "4. Exit\n";

        cout << "\nEnter your choice: ";

        if (!(cin >> choice)) {
            cout << "Invalid input!\n";
            cin.clear();
            cin.ignore(numeric_limits<streamsize>::max(), '\n');
            continue;
        }

        cin.ignore(numeric_limits<streamsize>::max(), '\n');

        switch (choice) {
            case 1:
                bookRoom();
                break;

            case 2:
                viewBookings();
                break;

            case 3:
                generateBill();
                break;

            case 4:
                cout << "Thank you for using our system!\n";
                break;

            default:
                cout << "Invalid choice! Try again.\n";
        }

    } while (choice != 4);

    return 0;
}
