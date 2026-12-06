# Campus Infrastructure and Resource management portal for NIT Warangal

A Web GIS portal for infrastructure and resource management at NIT Warangal.

**Live Demo:** [https://your-username.github.io/your-repo-name/](https://your-username.github.io/your-repo-name/)

## About

- **Web GIS portal for NIT Warangal** that maps the campus boundary, buildings, roads and open spaces on an interactive Leaflet.js map with toggleable layers and a legend.
- **Role-based complaint and query system** where students, faculty and admins log in, and users report infrastructure issues against a campus asset or map location, which admins can then review and manage.

## Tech Stack

- HTML, CSS, JavaScript
- Leaflet.js (Web GIS)
- GitHub Pages (deployment)

## How to Explore and Use the Website

### 1. Log in

- Choose a role tab: **Student**, **Faculty** or **Admin**.
- Enter the ID (for example, a roll number like `25cem5r01`). The hint under the box tells you if the format is valid.
- Add your name (optional) and click **Login & Enter Portal**.

### 2. Explore the map

- Drag to pan and scroll (or pinch) to zoom.
- Watch the coordinates bar at the bottom to see live latitude, longitude and zoom level.
- Click on buildings, roads or open spaces to see their details.

### 3. Control the layers

- Use the checkboxes in the **Layers** panel to show or hide the Campus Boundary, Buildings, Road Network and Open Spaces.
- Check the **Map Legend** to understand the colours and line styles.

### 4. File a complaint (Student or Faculty)

- In the right panel, choose an **Asset / Location**. The map highlights it.
- Select the **Issue Category** and **Priority**.
- Write a description and click **Submit Complaint**.

### 5. Manage complaints (Admin)

- Log in with the **Admin** role to open the **Complaint Management** panel.
- Review the submitted complaints and update them.

### 6. Log out

- Click **Logout** at the top right to switch roles and try the other views.

> **Tip:** Log in once as a Student to file a complaint, then log in as Admin to see how it is managed.

## Project Structure

```
├── index.html
├── styles.css
├── script.js
└── README.md
```


