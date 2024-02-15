This page contains CRC cards modelling our key classes according to this format:

| Class Name      | Responsibilities                    | Collaborators               |
|-----------------|-------------------------------------|-----------------------------|
| ExampleClass    | Responsibility 1<br>Responsibility 2<br>Responsibility 3 | CollaboratorClass1<br>CollaboratorClass2 |


| Class Name      | Responsibilities                    | Collaborators               |
|-----------------|-------------------------------------|-----------------------------|
| Event           | Tracks which __attendees__ are present via __QR code scans__<br>Created by an __organizer__<br>Has a __location__<br>Can be associated with a __poster image__<br>Can have a __promotional__ and/or __check-in QR code__|Attendee<br>QR code scan<br>Organizer<br>Location<br>Poster Image<br>Promotional QR code<br>Check-in QR code |

| Class Name      | Responsibilities                    | Collaborators               |
|-----------------|-------------------------------------|-----------------------------|
| Attendee        | Attends an __event__<br>Can scan an event's __check-in QR code__ or __promo QR code__<br>Has a profile<br>Can share/remove __profile details and pictures__<br>Can share their __location__ to the app| Event<br>Check-in QR code<br>Promotional QR code<br>Profile<br>Location |