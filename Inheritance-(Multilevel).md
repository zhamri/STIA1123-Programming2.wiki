## Vehicle Class
```java
class Vehicle {
    protected String manufacturer;

    public Vehicle(String manufacturer) {
        this.manufacturer = manufacturer;
    }

    public void start() {
        System.out.println(manufacturer + " vehicle is starting");
    }

    public void stop() {
        System.out.println(manufacturer + " vehicle is stopping");
    }
}
```

## Car Class
```java
class Car extends Vehicle {
    protected int numberOfSeats;
    protected String fuelType;
    protected boolean isConvertible;

    public Car(String manufacturer, int numberOfSeats, String fuelType, boolean isConvertible) {
        super(manufacturer);
        this.numberOfSeats = numberOfSeats;
        this.fuelType = fuelType;
        this.isConvertible = isConvertible;
    }

    public void accelerate() {
        System.out.println("Car is accelerating");
    }

    public void brake() {
        System.out.println("Car is braking");
    }

    public void honk() {
        System.out.println("Car is honking");
    }

    public void turnLightsOn() {
        System.out.println("Car lights are turned on");
    }

    public void turnLightsOff() {
        System.out.println("Car lights are turned off");
    }
}
```

## ElectricCar Class
```java
class ElectricCar extends Car {
    private int batteryCapacity;

    public ElectricCar(String manufacturer, int numberOfSeats, String fuelType,
                       boolean isConvertible, int batteryCapacity) {
        super(manufacturer, numberOfSeats, fuelType, isConvertible);
        this.batteryCapacity = batteryCapacity;
    }

    public void charge() {
        System.out.println("Electric car is charging");
    }

    public void displayBatteryCapacity() {
        System.out.println("Battery capacity: " + batteryCapacity + " kWh");
    }

    public void driveSilently() {
        System.out.println("Electric car is driving silently");
    }

    public void displayCarInfo() {
        System.out.println("Manufacturer: " + super.manufacturer);
        System.out.println("Number of seats: " + super.numberOfSeats);
        System.out.println("Fuel type: " + super.fuelType);
        System.out.println("Convertible: " + super.isConvertible);
    }

    public void autopilot() {
        System.out.println("Electric car is in autopilot mode");
    }
}
```