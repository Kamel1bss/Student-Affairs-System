# Student Affairs System

A JavaScript dashboard for managing students, courses, instructors and employees. Enroll a student in **Web APIs** and the table shows the course name, even though the saved record only contains its ID.

![Students sorted by name, with Mira enrolled in Web APIs](docs/enrollment.jpg)

## Run the dashboard

Use Node.js with npm, Python 3 and a browser. Start both terminals at the repository root. The UI needs the API at `http://localhost:3000`.

**Terminal 1 · Data.** Save this fictional dataset as `demo.json` in a separate temporary directory. In that directory, run the command below. The local server writes changes back to this file.

```json
{
  "employees": [
    {"id":"e1","name":"Demo Admin","email":"admin@example.test","password":"local-only","role":"admin"}
  ],
  "students": [
    {"id":"s1","name":"Mira","enrolledCourses":[]},
    {"id":"s2","name":"Ari","enrolledCourses":[]}
  ],
  "courses": [{"id":"c1","name":"Web APIs","credits":3}],
  "instructors": []
}
```

```bash
npx --yes json-server@0.17.4 --watch demo.json --host 127.0.0.1 --port 3000
```

**Terminal 2 · UI.** Serve the project directory from the repository root.

```bash
python -m http.server 8000 --bind 127.0.0.1 --directory project
```

Open [the local dashboard](http://127.0.0.1:8000/) and use the fictional admin values above. [Login](project/login.js) checks the role in the browser and keeps the session in the current tab. Use disposable data only.

## Enroll Mira

1. Choose **Students**, then **Enroll** beside Mira. Check **Web APIs** and click **Save Enrollments**.
2. Reload and return to **Students**. Mira’s row still shows **Web APIs**. The stored array is `["c1"]`.
3. Click **Name** to put Ari first, again to put Mira first, and a third time to clear the sort indicator. Clearing the indicator leaves the last row order in place.

[The enrollment form](project/home.js) fetches the full student before replacing the course selection. [The API wrapper](project/js/Api.js) sends the updated record with `PUT /students/s1`. [The student class](project/js/student.js) looks up each ID when rendering. It uses strict equality, so keep IDs as strings to match the checkbox values.

## Contributions

I added the table sorting and header styles. Numeric cells use a numeric comparison, while names use a locale-aware comparison. Sorting acts on the rows rendered on the current page. [Jimmyjr11](https://github.com/Jimmyjr11) contributed the initial setup, record operations, search and pagination.
