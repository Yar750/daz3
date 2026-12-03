# daz3

<img width="626" height="501" alt="image" src="https://github.com/user-attachments/assets/b3ea94b3-160b-4451-9ef6-894319eaa2ba" />

### Код программы для 9 дз :

**`vehicles.h`**

```cpp
#pragma once
#include <iostream>
#include <string>

using namespace std;

class Vehicle {
protected:
    string* brand;
    int* year;
    double* engineVolume;
    bool* isRunning;

public:
    Vehicle(string b = "Неизвестно", int y = 2000, double v = 1.5, bool r = false);
    Vehicle(const Vehicle&) = delete;
    Vehicle& operator=(const Vehicle&) = delete;
    virtual ~Vehicle();

    void setBrand(string b);
    void setYear(int y);
    void setEngineVolume(double v);
    void setIsRunning(bool r);

    string getBrand();
    int getYear();
    double getEngineVolume();
    bool getIsRunning();

    virtual void toggleEngine() = 0;
    virtual void info() = 0;
};

class Car : public Vehicle {
protected:
    int* doorsCount;

public:
    Car(string b = "Неизвестно", int y = 2000, double v = 1.5, bool r = false, int d = 4);
    Car(const Car&) = delete;
    Car& operator=(const Car&) = delete;
    ~Car() override;

    void setDoorsCount(int d);
    int getDoorsCount();

    void toggleEngine() override;
    void info() override;
};

class Truck : public Vehicle {
protected:
    double* payload;

public:
    Truck(string b = "Неизвестно", int y = 2000, double v = 1.5, bool r = false, double p = 5.0);
    Truck(const Truck&) = delete;
    Truck& operator=(const Truck&) = delete;
    ~Truck() override;

    void setPayload(double p);
    double getPayload();

    void toggleEngine() override;
    void info() override;
};

class ElectricCar : public Car {
protected:
    double* batteryCapacity;

public:
    ElectricCar(string b = "Неизвестно", int y = 2000, double v = 1.5,
        bool r = false, int d = 4, double c = 60.0);
    ElectricCar(const ElectricCar&) = delete;
    ElectricCar& operator=(const ElectricCar&) = delete;
    ~ElectricCar() override;

    void setBatteryCapacity(double c);
    double getBatteryCapacity();

    void toggleEngine() override;
    void info() override;
};

// Новый класс: автопарк, поле типа родительского класса Vehicle*
class Fleet {
private:
    string* fleetName;
    Vehicle* mainVehicle;

public:
    Fleet();
    Fleet(string name, int type);
    Fleet(const Fleet&) = delete;
    Fleet& operator=(const Fleet&) = delete;
    ~Fleet();

    string getFleetName();

    void showMainVehicle();
    void toggleMainVehicleEngine();
};
```

**`vehicles.cpp`**

```cpp
#include "vehicles.h"

// ===================== Vehicle =====================
Vehicle::Vehicle(string b, int y, double v, bool r) {
    cout << "[Vehicle Constructor]" << endl;
    brand = new string(b);
    year = new int(y);
    engineVolume = new double(v);
    isRunning = new bool(r);
}

Vehicle::~Vehicle() {
    cout << "[Vehicle Destructor]" << endl;
    delete brand;
    delete year;
    delete engineVolume;
    delete isRunning;
}

void Vehicle::setBrand(string b) { *brand = b; }
void Vehicle::setYear(int y) { *year = y; }
void Vehicle::setEngineVolume(double v) { *engineVolume = v; }
void Vehicle::setIsRunning(bool r) { *isRunning = r; }

string Vehicle::getBrand() { return *brand; }
int Vehicle::getYear() { return *year; }
double Vehicle::getEngineVolume() { return *engineVolume; }
bool Vehicle::getIsRunning() { return *isRunning; }

// ===================== Car =====================
Car::Car(string b, int y, double v, bool r, int d) : Vehicle(b, y, v, r) {
    cout << "[Car Constructor]" << endl;
    doorsCount = new int(d);
}

Car::~Car() {
    cout << "[Car Destructor]" << endl;
    delete doorsCount;
}

void Car::setDoorsCount(int d) { *doorsCount = d; }
int Car::getDoorsCount() { return *doorsCount; }

void Car::toggleEngine() {
    *isRunning = !*isRunning;
    cout << "Двигатель автомобиля " << *brand
         << (*isRunning ? " заведён." : " заглушен.") << endl;
}

void Car::info() {
    cout << "Автомобиль " << *brand << ", год: " << *year
        << ", объём: " << *engineVolume << " л"
        << ", дверей: " << *doorsCount
        << ", заведён: " << (*isRunning ? "да" : "нет") << endl;
}

// ===================== Truck =====================
Truck::Truck(string b, int y, double v, bool r, double p) : Vehicle(b, y, v, r) {
    cout << "[Truck Constructor]" << endl;
    payload = new double(p);
}

Truck::~Truck() {
    cout << "[Truck Destructor]" << endl;
    delete payload;
}

void Truck::setPayload(double p) { *payload = p; }
double Truck::getPayload() { return *payload; }

void Truck::toggleEngine() {
    *isRunning = !*isRunning;
    cout << "Двигатель грузовика " << *brand
         << (*isRunning ? " заведён." : " заглушен.") << endl;
}

void Truck::info() {
    cout << "Грузовик " << *brand << ", год: " << *year
        << ", объём: " << *engineVolume << " л"
        << ", грузоподъёмность: " << *payload << " т"
        << ", заведён: " << (*isRunning ? "да" : "нет") << endl;
}

// ===================== ElectricCar =====================
ElectricCar::ElectricCar(string b, int y, double v, bool r, int d, double c)
    : Car(b, y, v, r, d) {
    cout << "[ElectricCar Constructor]" << endl;
    batteryCapacity = new double(c);
}

ElectricCar::~ElectricCar() {
    cout << "[ElectricCar Destructor]" << endl;
    delete batteryCapacity;
}

void ElectricCar::setBatteryCapacity(double c) { *batteryCapacity = c; }
double ElectricCar::getBatteryCapacity() { return *batteryCapacity; }

void ElectricCar::toggleEngine() {
    *isRunning = !*isRunning;
    cout << "Электродвигатель " << *brand
         << (*isRunning ? " заведён." : " заглушен.") << endl;
}

void ElectricCar::info() {
    cout << "Электромобиль " << *brand << ", год: " << *year
        << ", дверей: " << *doorsCount
        << ", батарея: " << *batteryCapacity << " кВт·ч"
        << ", заведён: " << (*isRunning ? "да" : "нет") << endl;
}

// ===================== Fleet =====================
Fleet::Fleet() {
    cout << "[Fleet Constructor]" << endl;
    mainVehicle = new Car();
    fleetName = new string("Без названия");
}

Fleet::Fleet(string name, int type) {
    cout << "[Fleet Constructor]" << endl;
    if (type == 2)
        mainVehicle = new Car("Kia", 2021, 1.6, false, 4);
    else if (type == 3)
        mainVehicle = new Truck("MAN", 2019, 15.0, false, 30.0);
    else
        mainVehicle = new ElectricCar("Nissan Leaf", 2022, 0.0, false, 5, 40.0);
    fleetName = new string(name);
}

Fleet::~Fleet() {
    cout << "[Fleet Destructor]" << endl;
    delete mainVehicle;
    delete fleetName;
}

string Fleet::getFleetName() { return *fleetName; }

void Fleet::showMainVehicle() {
    cout << "Главное ТС автопарка: ";
    mainVehicle->info();
}

void Fleet::toggleMainVehicleEngine() {
    mainVehicle->toggleEngine();
}
```

**`main.cpp`**

```cpp
#include <iostream>
#include <clocale>
#include "vehicles.h"

using namespace std;

int main() {
    setlocale(LC_ALL, "Russian");

    Car* c = new Car("BMW", 2022, 3.0, false, 5);
    c->info();
    c->toggleEngine();
    delete c;

    Truck* t = new Truck("Volvo", 2018, 12.0, false, 25.0);
    t->info();
    t->toggleEngine();
    delete t;

    ElectricCar* e = new ElectricCar("Tesla", 2023, 0.0, false, 4, 120.0);
    e->info();
    e->toggleEngine();
    delete e;

    Vehicle* fleet[3];
    fleet[0] = new Car("Kia", 2021, 1.6, false, 4);
    fleet[1] = new Truck("MAN", 2019, 15.0, false, 30.0);
    fleet[2] = new ElectricCar("Nissan Leaf", 2022, 0.0, false, 5, 40.0);

    for (int i = 0; i < 3; i++) {
        fleet[i]->info();
        fleet[i]->toggleEngine();
    }

    for (int i = 0; i < 3; i++) {
        delete fleet[i];
    }

    int choice;
    cout << "Выберите тип транспортного средства (2-Car, 3-Truck, 4-ElectricCar): ";
    cin >> choice;

    Vehicle* userObj = nullptr;

    if (choice == 2) {
        userObj = new Car("UserCar", 2022, 3.0, false, 5);
    }
    else if (choice == 3) {
        userObj = new Truck("UserTruck", 2018, 12.0, false, 25.0);
    }
    else if (choice == 4) {
        userObj = new ElectricCar("UserElectric", 2023, 0.0, false, 4, 120.0);
    }
    else {
        cout << "Неверный выбор. Создан Car по умолчанию." << endl;
        userObj = new Car();
    }

    userObj->info();
    userObj->toggleEngine();

    delete userObj;

    Car staticCar("StaticCar", 2020, 2.5, false, 4);
    Truck staticTruck("StaticTruck", 2015, 10.0, false, 20.0);
    ElectricCar staticElectric("StaticElectric", 2024, 0.0, false, 4, 100.0);

    staticCar.info();
    staticCar.toggleEngine();

    staticTruck.info();
    staticTruck.toggleEngine();

    staticElectric.info();
    staticElectric.toggleEngine();

    cout << endl;
    cout << "=== Демонстрация класса Fleet ===" << endl;

    Fleet fleet1;
    cout << "Название: " << fleet1.getFleetName() << endl;
    fleet1.showMainVehicle();
    fleet1.toggleMainVehicleEngine();

    cout << endl;

    Fleet fleet2("Городской парк", 3);
    cout << "Название: " << fleet2.getFleetName() << endl;
    fleet2.showMainVehicle();
    fleet2.toggleMainVehicleEngine();

    cout << endl;
    cout << "Выход из main — деструкторы:" << endl;
    return 0;
}
```

<img width="611" height="686" alt="image" src="https://github.com/user-attachments/assets/28900de9-72c0-4052-b81c-1f9e981aaef5" />

### Код программы для 10 дз:

**`vehicles.h`**

```cpp
#pragma once
#include <iostream>
#include <string>

using namespace std;

class Vehicle {
protected:
    string* brand;
    int* year;
    double* engineVolume;
    bool* isRunning;

public:
    Vehicle(string b = "Неизвестно", int y = 2000, double v = 1.5, bool r = false);
    Vehicle(const Vehicle&) = delete;
    Vehicle& operator=(const Vehicle&) = delete;
    virtual ~Vehicle();

    void setBrand(string b);
    void setYear(int y);
    void setEngineVolume(double v);
    void setIsRunning(bool r);

    string getBrand();
    int getYear();
    double getEngineVolume();
    bool getIsRunning();

    virtual void toggleEngine() = 0;
    virtual void info() = 0;
};

class Car : public Vehicle {
protected:
    int* doorsCount;

public:
    Car(string b = "Неизвестно", int y = 2000, double v = 1.5, bool r = false, int d = 4);
    Car(const Car&) = delete;
    Car& operator=(const Car&) = delete;
    ~Car() override;

    void setDoorsCount(int d);
    int getDoorsCount();

    void toggleEngine() override;
    void info() override;
};

class Truck : public Vehicle {
protected:
    double* payload;

public:
    Truck(string b = "Неизвестно", int y = 2000, double v = 1.5, bool r = false, double p = 5.0);
    Truck(const Truck&) = delete;
    Truck& operator=(const Truck&) = delete;
    ~Truck() override;

    void setPayload(double p);
    double getPayload();

    void toggleEngine() override;
    void info() override;
};

class ElectricCar : public Car {
protected:
    double* batteryCapacity;

public:
    ElectricCar(string b = "Неизвестно", int y = 2000, double v = 1.5,
        bool r = false, int d = 4, double c = 60.0);
    ElectricCar(const ElectricCar&) = delete;
    ElectricCar& operator=(const ElectricCar&) = delete;
    ~ElectricCar() override;

    void setBatteryCapacity(double c);
    double getBatteryCapacity();

    void toggleEngine() override;
    void info() override;
};

// Новый класс: автопарк, поле типа родительского класса Vehicle*
class Fleet {
private:
    string* fleetName;
    Vehicle* mainVehicle;

public:
    Fleet();
    Fleet(string name, int type);
    Fleet(const Fleet&) = delete;
    Fleet& operator=(const Fleet&) = delete;
    ~Fleet();

    string getFleetName();

    void showMainVehicle();
    void toggleMainVehicleEngine();

    // Изменение общих параметров вложенного поля
    void changeBrand(string b);
    void changeYear(int y);
    void changeEngineVolume(double v);
    void changeIsRunning(bool r);

    // Изменение специфичных параметров через нисходящее приведение
    bool changeDoorsCount(int d);
    bool changePayload(double p);
    bool changeBatteryCapacity(double c);

    // Статический метод создания объекта
    static Fleet* create(string name, int type);
};
```

**`vehicles.cpp`**

```cpp
#include "vehicles.h"

// ===================== Vehicle =====================
Vehicle::Vehicle(string b, int y, double v, bool r) {
    cout << "[Vehicle Constructor]" << endl;
    brand = new string(b);
    year = new int(y);
    engineVolume = new double(v);
    isRunning = new bool(r);
}

Vehicle::~Vehicle() {
    cout << "[Vehicle Destructor]" << endl;
    delete brand;
    delete year;
    delete engineVolume;
    delete isRunning;
}

void Vehicle::setBrand(string b) { *brand = b; }
void Vehicle::setYear(int y) { *year = y; }
void Vehicle::setEngineVolume(double v) { *engineVolume = v; }
void Vehicle::setIsRunning(bool r) { *isRunning = r; }

string Vehicle::getBrand() { return *brand; }
int Vehicle::getYear() { return *year; }
double Vehicle::getEngineVolume() { return *engineVolume; }
bool Vehicle::getIsRunning() { return *isRunning; }

// ===================== Car =====================
Car::Car(string b, int y, double v, bool r, int d) : Vehicle(b, y, v, r) {
    cout << "[Car Constructor]" << endl;
    doorsCount = new int(d);
}

Car::~Car() {
    cout << "[Car Destructor]" << endl;
    delete doorsCount;
}

void Car::setDoorsCount(int d) { *doorsCount = d; }
int Car::getDoorsCount() { return *doorsCount; }

void Car::toggleEngine() {
    *isRunning = !*isRunning;
    cout << "Двигатель автомобиля " << *brand
         << (*isRunning ? " заведён." : " заглушен.") << endl;
}

void Car::info() {
    cout << "Автомобиль " << *brand << ", год: " << *year
        << ", объём: " << *engineVolume << " л"
        << ", дверей: " << *doorsCount
        << ", заведён: " << (*isRunning ? "да" : "нет") << endl;
}

// ===================== Truck =====================
Truck::Truck(string b, int y, double v, bool r, double p) : Vehicle(b, y, v, r) {
    cout << "[Truck Constructor]" << endl;
    payload = new double(p);
}

Truck::~Truck() {
    cout << "[Truck Destructor]" << endl;
    delete payload;
}

void Truck::setPayload(double p) { *payload = p; }
double Truck::getPayload() { return *payload; }

void Truck::toggleEngine() {
    *isRunning = !*isRunning;
    cout << "Двигатель грузовика " << *brand
         << (*isRunning ? " заведён." : " заглушен.") << endl;
}

void Truck::info() {
    cout << "Грузовик " << *brand << ", год: " << *year
        << ", объём: " << *engineVolume << " л"
        << ", грузоподъёмность: " << *payload << " т"
        << ", заведён: " << (*isRunning ? "да" : "нет") << endl;
}

// ===================== ElectricCar =====================
ElectricCar::ElectricCar(string b, int y, double v, bool r, int d, double c)
    : Car(b, y, v, r, d) {
    cout << "[ElectricCar Constructor]" << endl;
    batteryCapacity = new double(c);
}

ElectricCar::~ElectricCar() {
    cout << "[ElectricCar Destructor]" << endl;
    delete batteryCapacity;
}

void ElectricCar::setBatteryCapacity(double c) { *batteryCapacity = c; }
double ElectricCar::getBatteryCapacity() { return *batteryCapacity; }

void ElectricCar::toggleEngine() {
    *isRunning = !*isRunning;
    cout << "Электродвигатель " << *brand
         << (*isRunning ? " заведён." : " заглушен.") << endl;
}

void ElectricCar::info() {
    cout << "Электромобиль " << *brand << ", год: " << *year
        << ", дверей: " << *doorsCount
        << ", батарея: " << *batteryCapacity << " кВт·ч"
        << ", заведён: " << (*isRunning ? "да" : "нет") << endl;
}

// ===================== Fleet =====================
Fleet::Fleet() {
    cout << "[Fleet Constructor]" << endl;
    mainVehicle = new Car();
    fleetName = new string("Без названия");
}

Fleet::Fleet(string name, int type) {
    cout << "[Fleet Constructor]" << endl;
    if (type == 2)
        mainVehicle = new Car("Kia", 2021, 1.6, false, 4);
    else if (type == 3)
        mainVehicle = new Truck("MAN", 2019, 15.0, false, 30.0);
    else
        mainVehicle = new ElectricCar("Nissan Leaf", 2022, 0.0, false, 5, 40.0);
    fleetName = new string(name);
}

Fleet::~Fleet() {
    cout << "[Fleet Destructor]" << endl;
    delete mainVehicle;
    delete fleetName;
}

string Fleet::getFleetName() { return *fleetName; }

void Fleet::showMainVehicle() {
    cout << "Главное ТС автопарка: ";
    mainVehicle->info();
}

void Fleet::toggleMainVehicleEngine() {
    mainVehicle->toggleEngine();
}

void Fleet::changeBrand(string b) { mainVehicle->setBrand(b); }
void Fleet::changeYear(int y) { mainVehicle->setYear(y); }
void Fleet::changeEngineVolume(double v) { mainVehicle->setEngineVolume(v); }
void Fleet::changeIsRunning(bool r) { mainVehicle->setIsRunning(r); }

bool Fleet::changeDoorsCount(int d) {
    Car* car = dynamic_cast<Car*>(mainVehicle);
    if (car == nullptr) {
        cout << "Главное ТС не Car — двери не изменить." << endl;
        return false;
    }
    car->setDoorsCount(d);
    return true;
}

bool Fleet::changePayload(double p) {
    Truck* truck = dynamic_cast<Truck*>(mainVehicle);
    if (truck == nullptr) {
        cout << "Главное ТС не Truck — грузоподъёмность не изменить." << endl;
        return false;
    }
    truck->setPayload(p);
    return true;
}

bool Fleet::changeBatteryCapacity(double c) {
    ElectricCar* ec = dynamic_cast<ElectricCar*>(mainVehicle);
    if (ec == nullptr) {
        cout << "Главное ТС не ElectricCar — батарею не изменить." << endl;
        return false;
    }
    ec->setBatteryCapacity(c);
    return true;
}

Fleet* Fleet::create(string name, int type) {
    return new Fleet(name, type);
}
```

**`main.cpp`**

```cpp
#include <iostream>
#include <clocale>
#include "vehicles.h"

using namespace std;

int main() {
    setlocale(LC_ALL, "Russian");

    Car* c = new Car("BMW", 2022, 3.0, false, 5);
    c->info();
    c->toggleEngine();
    delete c;

    Truck* t = new Truck("Volvo", 2018, 12.0, false, 25.0);
    t->info();
    t->toggleEngine();
    delete t;

    ElectricCar* e = new ElectricCar("Tesla", 2023, 0.0, false, 4, 120.0);
    e->info();
    e->toggleEngine();
    delete e;

    Vehicle* fleet[3];
    fleet[0] = new Car("Kia", 2021, 1.6, false, 4);
    fleet[1] = new Truck("MAN", 2019, 15.0, false, 30.0);
    fleet[2] = new ElectricCar("Nissan Leaf", 2022, 0.0, false, 5, 40.0);

    for (int i = 0; i < 3; i++) {
        fleet[i]->info();
        fleet[i]->toggleEngine();
    }

    for (int i = 0; i < 3; i++) {
        delete fleet[i];
    }

    int choice;
    cout << "Выберите тип транспортного средства (2-Car, 3-Truck, 4-ElectricCar): ";
    cin >> choice;

    Vehicle* userObj = nullptr;

    if (choice == 2) {
        userObj = new Car("UserCar", 2022, 3.0, false, 5);
    }
    else if (choice == 3) {
        userObj = new Truck("UserTruck", 2018, 12.0, false, 25.0);
    }
    else if (choice == 4) {
        userObj = new ElectricCar("UserElectric", 2023, 0.0, false, 4, 120.0);
    }
    else {
        cout << "Неверный выбор. Создан Car по умолчанию." << endl;
        userObj = new Car();
    }

    userObj->info();
    userObj->toggleEngine();

    delete userObj;

    Car staticCar("StaticCar", 2020, 2.5, false, 4);
    Truck staticTruck("StaticTruck", 2015, 10.0, false, 20.0);
    ElectricCar staticElectric("StaticElectric", 2024, 0.0, false, 4, 100.0);

    staticCar.info();
    staticCar.toggleEngine();

    staticTruck.info();
    staticTruck.toggleEngine();

    staticElectric.info();
    staticElectric.toggleEngine();

    cout << endl;
    cout << "=== Демонстрация класса Fleet ===" << endl;

    Fleet fleet1;
    cout << "Название: " << fleet1.getFleetName() << endl;
    fleet1.showMainVehicle();
    fleet1.toggleMainVehicleEngine();

    cout << endl;

    Fleet fleet2("Городской парк", 3);
    cout << "Название: " << fleet2.getFleetName() << endl;
    fleet2.showMainVehicle();
    fleet2.toggleMainVehicleEngine();

    cout << endl;
    cout << "=== Изменение параметров (fleet1) ===" << endl;
    fleet1.changeBrand("Lada");
    fleet1.changeYear(2024);
    fleet1.changeEngineVolume(2.0);
    fleet1.changeIsRunning(true);
    fleet1.changeDoorsCount(3);
    fleet1.changePayload(10.0);
    fleet1.changeBatteryCapacity(50.0);
    fleet1.showMainVehicle();

    cout << endl;
    cout << "=== Изменение параметров (fleet2) ===" << endl;
    fleet2.changeBrand("Scania");
    fleet2.changeYear(2020);
    fleet2.changeEngineVolume(16.0);
    fleet2.changeIsRunning(true);
    fleet2.changeDoorsCount(2);
    fleet2.changePayload(40.0);
    fleet2.changeBatteryCapacity(80.0);
    fleet2.showMainVehicle();

    cout << endl;
    cout << "=== Статический метод Fleet::create ===" << endl;
    Fleet* fleet3 = Fleet::create("Новый парк", 4);
    cout << "Название: " << fleet3->getFleetName() << endl;
    fleet3->showMainVehicle();
    delete fleet3;

    cout << endl;
    cout << "Выход из main — деструкторы:" << endl;
    return 0;
}
```

## Реализация и компиляция:

<img width="610" height="634" alt="image" src="https://github.com/user-attachments/assets/e9bbdcda-694e-48a6-9c63-6d5775fbe95a" />


<img width="849" height="807" alt="image" src="https://github.com/user-attachments/assets/fec4fa4f-293a-48b5-bf90-f529ffa6a025" />
