## Components responsibilities
* event-calendar-api - public Rest service allowing to create events and make registrations to those events.
* Upon registration, attendee details(name, surname, email) is forwarded to address-book downstream service.

## Persisted Entities
* event(component event-calendar-api) - scheduled event
* attendee(component address-book) - person attending one of the events
* registration(component event-calendar-api) - holds event id and attendee details id to map event and its audience.

![component-diagram](https://github.com/stranger08/event-calendar-api/blob/main/docs/component-diagram.png)