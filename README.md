#include <iostream>
#include <string>
using namespace std;

class Ticket {
protected:
    string ticketID;
    string source;
    string destination;
    float distance;
public:
    void setTicketInfo() {
        cout << "Enter Ticket ID: ";
        cin >> ticketID;
        cout << "Enter Source: ";
        cin >> source;
        cout << "Enter Destination: ";
        cin >> destination;
        cout << "Enter Distance (km): ";
        cin >> distance;
    }

    void displayTicketInfo() const {
        cout << "Ticket ID     : " << ticketID << endl;
        cout << "Source        : " << source << endl;
        cout << "Destination   : " << destination << endl;
        cout << "Distance      : " << distance << " km" << endl;
    }

    virtual float calculateFare() const {
        return distance * 1.0f;
    }

    virtual ~Ticket() {}
};

class TrainTicket : private Ticket {
private:
    string coachType;
public:
    void setTrainInfo() {
        cout << "\n--- Enter Train Ticket Information ---\n";
        setTicketInfo();

        cout << "Enter Coach Type (AC / Sleeper / General): ";
        cin >> coachType;
    }

    float calculateFare() const override {
        float fare = distance * 1.0f;

        if (coachType == "AC" || coachType == "ac")
            fare += 200;
        else if (coachType == "Sleeper" || coachType == "sleeper")
            fare += 100;

        return fare;
    }

    void displayTrainTicket() const {
        cout << "\n----- Train Ticket Details -----\n";
        displayTicketInfo();
        cout << "Coach Type    : " << coachType << endl;
        cout << "Total Fare    : " << calculateFare() << " tk\n";
    }
};

class FlightTicket : protected Ticket {
private:
    string seatClass;
    float luggageWeight;
public:
    void setFlightInfo() {
        cout << "\n--- Enter Flight Ticket Information ---\n";
        setTicketInfo();

        cout << "Enter Seat Class (Economy / Business): ";
        cin >> seatClass;

        cout << "Enter Luggage Weight (kg): ";
        cin >> luggageWeight;
    }

    float calculateFare() const override {
        float fare = distance * 25.0f;

        if (seatClass == "Business" || seatClass == "business")
            fare += 20000;

        if (luggageWeight > 20)
            fare += (luggageWeight - 20) * 5000;

        return fare;
    }

    void displayFlightTicket() const {
        cout << "\n----- Flight Ticket Details -----\n";
        displayTicketInfo();
        cout << "Seat Class    : " << seatClass << endl;
        cout << "Luggage       : " << luggageWeight << " kg\n";
        cout << "Total Fare    : " << calculateFare() << " tk\n";
    }
};

int main() {
    TrainTicket train;
    FlightTicket flight;

    train.setTrainInfo();
    flight.setFlightInfo();

    cout << "\n========== ALL TICKET DETAILS ==========\n";
    train.displayTrainTicket();
    flight.displayFlightTicket();

    return 0;
}
# Assignment
