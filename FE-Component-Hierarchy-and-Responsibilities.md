# Component Hierarchy and Responsibilities
* **Shared Components:** Establish a library of reusable UI components like buttons, inputs, modals, etc. These will be used across different pages to ensure consistency and reduce code duplication.
* **Layout Components:** Create components that define the page layout, such as headers, footers, and navigation bars. These can be used to wrap page-specific content.
* **Page Components:** As you've defined - Admin Page, Events Listing Page, and Event Details Page. Each of these will contain the specific layout and functionality relevant to that part of the application.
* **Container Components:** For each page, have container components that manage fetching data and handling business logic, passing this data down to presentational components.
* **Presentational Components:** These are components focused purely on UI, receiving data as props. For example, in the Events Listing Page, you might have an EventCard component that displays the event details.

![SD_fe_struct](https://github.com/tothricsaj/StormDragon/assets/16375198/ad2e2f29-f223-460d-b0cc-c448705a4382)


## Event Listing Page
* **EventCard Component:** Displays a summary of each event. This component includes essential information such as the event's title, a brief description, and the event date. Each EventCard is clickable.
* **Interaction:** When a user clicks on an EventCard, the application routes the user to the corresponding Event Details Page for that specific event.

## Event Details Page
* **EventDetailsView Component:** Shows detailed information about the event. It includes a full description, date, location, and other relevant details.
* **BookingForm Component:** Allows users to apply to the event. This form might include fields for user information, the number of participants, and a submit button.
* **Data Flow:** When a user submits the BookingForm, the application processes the application to the event, potentially communicating with a backend service to register the user's participation.

![SD_event_flow](https://github.com/tothricsaj/StormDragon/assets/16375198/4ab109b1-1e26-46e0-94f1-d0ee3e2da592)

### Method (Continued)

#### Admin Page
The Admin Page serves as the control panel for managing events. It includes several key components designed to facilitate the creation, modification, and oversight of event details:

- **AdminForm Component**: Allows for the input and modification of event details. Fields include event name, description, date, location, and other relevant information.
- **AdminControls Component**: Provides buttons or other controls for submitting new events, updating existing events, and possibly deleting events. This component handles the interaction with backend services to store and manage the event data.

#### Interaction and Data Flow
- **Data Input**: Administrators enter or modify event information through the `AdminForm`.
- **Data Submission**: Upon submitting the form via `AdminControls`, the data is sent to the backend. Depending on the operation (create, update, delete), the backend processes these changes, which then reflect across the user-facing parts of the application.


![SD_admin-dataflow](https://github.com/tothricsaj/StormDragon/assets/16375198/46c4f697-8a4f-4b25-9269-ea1068032bf5)
