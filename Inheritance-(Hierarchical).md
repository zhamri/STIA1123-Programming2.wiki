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
    private int numberOfSeats;
    private String fuelType;
    private boolean isConvertible;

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

    public void turnLightsOn() {
        System.out.println("Car lights are turned on");
    }

    public void turnLightsOff() {
        System.out.println("Car lights are turned off");
    }

    public void displayCarInfo() {
        System.out.println("Manufacturer: " + super.manufacturer);
        System.out.println("Number of Seats: " + numberOfSeats);
        System.out.println("Fuel type: " + fuelType);
        System.out.println("Convertible: " + isConvertible);
    }
}
```

## Bus Class
```java
class Bus extends Vehicle {
    private int seatingCapacity;
    private String busType;
    private boolean isDoubleDecker;

    public Bus(String manufacturer, int seatingCapacity, String busType, boolean isDoubleDecker) {
        super(manufacturer);
        this.seatingCapacity = seatingCapacity;
        this.busType = busType;
        this.isDoubleDecker = isDoubleDecker;
    }

    public void openDoors() {
        System.out.println("Bus doors opened");
    }

    public void closeDoors() {
        System.out.println("Bus doors closed");
    }

    public void accelerate() {
        System.out.println("Bus is accelerating");
    }

    public void brake() {
        System.out.println("Bus is braking");
    }

    public void displayBusInfo() {
        System.out.println("Manufacturer: " + super.manufacturer);
        System.out.println("Seating capacity: " + seatingCapacity);
        System.out.println("Bus type: " + busType);
        System.out.println("Double decker: " + isDoubleDecker);
    }
}
```