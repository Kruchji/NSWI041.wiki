This page contains the analysis for the E-Stop project.

# Functional Requirements

## Actors

- Hitchhiker - A person using the E-Stop app looking for available rides.
- Driver - A person that has the E-Stop app launched and is driving a car.

## User Stories

See the [list of all user stories](https://github.com/Kruchji/NSWI041/issues?q=is%3Aissue%20state%3Aopen%20label%3A%22User%20Story%22).

## Use Cases

See the [list of all use cases](https://github.com/Kruchji/NSWI041/issues?q=is%3Aissue%20state%3Aopen%20label%3A%22Use%20Case%22).

### Establishing Rides

See the [list of use cases related to establishing rides](https://github.com/Kruchji/NSWI041/issues?q=is%3Aissue%20state%3Aopen%20label%3A%22subdomain%3Aestablishing%20rides%22%20label%3A%22Use%20Case%22).

![Diagram image](https://raw.githubusercontent.com/Kruchji/NSWI041/refs/heads/main/documentation/uml/uml-usecase-diagram-establishing-rides.svg)

_(see the [source](https://github.com/Kruchji/NSWI041/blob/main/documentation/uml/uml-usecase-diagram-establishing-rides.plantuml))_

### Managing Rides

See the [list of use cases related to managing rides](https://github.com/Kruchji/NSWI041/issues?q=is%3Aissue%20state%3Aopen%20label%3A%22subdomain%3Amanaging%20rides%22%20label%3A%22Use%20Case%22%20).

![Diagram image](https://raw.githubusercontent.com/Kruchji/NSWI041/refs/heads/main/documentation/uml/uml-usecase-diagram-managing-rides.svg)

_(see the [source](https://github.com/Kruchji/NSWI041/blob/main/documentation/uml/uml-usecase-diagram-managing-rides.plantuml))_

# Domain Model

![Diagram image](https://raw.githubusercontent.com/Kruchji/NSWI041/refs/heads/main/documentation/uml/uml-class-diagram.svg)

_(see the [source](https://github.com/Kruchji/NSWI041/blob/main/documentation/uml/uml-class-diagram.plantuml))_

## Classes

### User

A human being who wants to participate in hitchhiking.

### Hitchhiker

A user who travels to their destination using hitchhiking provided by drivers.

### Driver

A user  who picks up hitchhikers going the same way using their vehicle.

### Vehicle

A vehicle driven by driver and having capacity for some number of hitchhikers.

### Ride

An activity that driver gives to hitchhiker to take them closer to their destination.

### Destination

A place that hitchhiker or driver wants to get to.

### Driver rating

A score given by hitchhikers to a driver after a ride, representing the hitchhiker’s satisfaction with the driver.

### Route

A path from the user’s starting point to their destination, which can be used to match drivers' and hitchikers' paths.

### Driver listing

A list of drivers providing info for each, including their ratings.

### Ride Request

An entity representing a hitchhiker’s interest in joining a ride.

### Preferences

Settings expressed by a user that indicate their desired conditions or constraints for rides.