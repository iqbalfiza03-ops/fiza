
#include <iostream>
using namespace std;

int main()
{
    int temperature;
    int choice;

    cout << "==================================" << endl;
    cout << "   SMART WEATHER OUTFIT ADVISER" << endl;
    cout << "==================================" << endl;

    cout << "\nEnter Temperature in Celsius: ";
    cin >> temperature;

    cout << "\nSelect Weather Condition:" << endl;
    cout << "1. Sunny" << endl;
    cout << "2. Rainy" << endl;
    cout << "3. Cloudy" << endl;
    cout << "4. Windy" << endl;

    cout << "\nEnter your choice (1-4): ";
    cin >> choice;

    cout << "\n===== OUTFIT SUGGESTION =====" << endl;

    if (temperature >= 30)
    {
        cout << "Weather is Hot!" << endl;
        cout << "Wear T-shirt, cotton clothes and sandals." << endl;
    }
    else if (temperature >= 20)
    {
        cout << "Weather is Pleasant!" << endl;
        cout << "Wear a shirt, jeans and comfortable shoes." << endl;
    }
    else if (temperature >= 10)
    {
        cout << "Weather is Cool!" << endl;
        cout << "Wear a sweater or light jacket." << endl;
    }
    else
    {
        cout << "Weather is Very Cold!" << endl;
        cout << "Wear a warm coat, sweater and scarf." << endl;
    }

    if (choice == 1)
    {
        cout << "Tip: Wear sunglasses and apply sunscreen." << endl;
    }
    else if (choice == 2)
    {
        cout << "Tip: Carry an umbrella and wear waterproof shoes." << endl;
    }
    else if (choice == 3)
    {
        cout << "Tip: Carry a light jacket." << endl;
    }
    else if (choice == 4)
    {
        cout << "Tip: Wear a windproof jacket." << endl;
    }
    else
    {
        cout << "Invalid weather choice!" << endl;
    }

    cout << "\nThank you for using Smart Weather Outfit Adviser!" << endl;

    return 0;
}
