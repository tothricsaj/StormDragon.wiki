# Component Hierarchy and Responsibilities
* **Shared Components:** Establish a library of reusable UI components like buttons, inputs, modals, etc. These will be used across different pages to ensure consistency and reduce code duplication.
* **Layout Components:** Create components that define the page layout, such as headers, footers, and navigation bars. These can be used to wrap page-specific content.
* **Page Components:** As you've defined - Admin Page, Events Listing Page, and Event Details Page. Each of these will contain the specific layout and functionality relevant to that part of the application.
* **Container Components:** For each page, have container components that manage fetching data and handling business logic, passing this data down to presentational components.
* **Presentational Components:** These are components focused purely on UI, receiving data as props. For example, in the Events Listing Page, you might have an EventCard component that displays the event details.

![SD_fe_struct](https://github.com/tothricsaj/StormDragon/assets/16375198/ad2e2f29-f223-460d-b0cc-c448705a4382)
