Frontend Architecture

The frontend consists of multiple pages based on the user's role (Admin or User). The overall layout includes a header, a main content section for each page, and a footer.

Header

Site Name: BookShelf (clickable, redirects to the homepage).
Log Out Button: Accessible to all logged-in users.
Navigation Menu: Links to different sections based on the user’s role (e.g., Books, Users for admins).
Footer

Displays the current date and the version of the application.
Pages for Users
Login Page

Users enter their credentials (username and password).
On successful login, users are redirected to their Home page.
Home Page (User)

Displays the user's activity, such as download history and personal information (username and password).
Users can update their password here.
Books Page (User)

Shows a list of all available books with a Download button next to each.
Includes Filter, Sort, and view by Author functionalities.
Future updates may allow more advanced filters like genre or year.
Pages for Admins
Home Page (Admin)

Similar to the User’s Home page, but with admin-specific controls.
Books Page (Admin)

Includes all user functionalities, with additional admin-specific actions:
Delete button: Allows admins to remove books.
Add Book Form: A form at the top to upload new book files.
Users Page (Admin)

Lists all users with the following actions:
Create User: Button opens a form to create a new user or admin.
Edit, Delete, and Restrict buttons next to each user for admins.
Contact Us Placement

Can be added either in the footer or as a link in the navigation menu, leading to a form where users can submit inquiries or feedback.
