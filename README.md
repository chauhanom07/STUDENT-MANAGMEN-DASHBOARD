<img width="1911" height="908" alt="Screenshot 2027-01-01 193505" src="https://github.com/user-attachments/assets/040f8f17-a100-4786-b39d-9d75e41a3f80" />
# Student Management Dashboard

A responsive Express.js and EJS student management dashboard for viewing student enrollment, fee status, academic marks, and individual student profiles.

## Features

- Dashboard with total student, paid fee, and pending fee statistics
- Responsive student directory with course, age, marks, performance, and fee details
- Individual student profile pages
- Performance and fee status badges<img width="1910" height="912" alt="Screenshot 2027-01-01 194058" src="https://github.com/user-attachments/assets/095abcc5-a995-4424-a6c1-d88347cf9ad4" />


- Shared navigation and footer across all pages
- Responsive layout for desktop, tablet, and mobile devices
- Premium dark-header and light-card interface

## Tech Stack

- Node.js
- Express.js
- EJS
- HTML5
- CSS3

## Project Structure

```text
taskharsh/
|-- app.js
|-- package.json
|-- package-lock.json
|-- public/
|   `-- style.css
`-- views/
    |-- dashboard.ejs
    |-- student.ejs
    |-- student-details.ejs
    `-- partials/
        |-- navbar.ejs
        `-- footer.ejs
```

## Requirements

- Node.js 18 or later
- npm

## Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/chauhanom07/STUDENT-MANAGMEN-DASHBOARD.git
   cd STUDENT-MANAGMEN-DASHBOARD
   ```

2. Install dependencies:

   ```bash
   npm install
   ```

3. Start the application:

   ```bash
   npm start
   ```

4. Open `http://localhost:3000` in a browser.

## Routes

| Route | Description |
| --- | --- |
| `/` | Student dashboard and fee statistics |
| `/students` | Complete student directory |
| `/students/:id` | Individual student details |

## Implementation Overview

The Express application stores an array of student objects in `app.js`. EJS templates render dashboard totals and student records dynamically. Express static middleware serves the shared stylesheet from the `public` directory.

Student fees and academic performance are calculated in the views:

- Marks of 80 or above display **Excellent**
- Marks from 50 to 79 display **Average**
- Marks below 50 display **Needs Improvement**
- Boolean fee status displays **Paid** or **Pending**

## Future Improvements

- Add database support
- Add create, edit, and delete student operations
- Add authentication and role-based access
- Add search, filtering, and sorting
- Add pagination for large student lists
- Add automated tests

## License

This project is for learning and educational purposes.
