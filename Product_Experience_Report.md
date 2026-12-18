# Product Experience Report – Weekly Timetable

## 1. Product Overview
Weekly Timetable is a simple static web application that displays a Monday–Saturday student timetable. It is built using HTML and includes a Jenkins pipeline.

## 2. Existing Functionality
- Displays six days of the week.
- Shows four periods per day.
- Contains predefined subjects and activities.
- Uses Jenkins stages for Build, Test and Deploy.
- Archives the HTML file as a pipeline artifact.

## 3. Positive Aspects
- Simple and easy-to-understand interface.
- Timetable information is clearly organized.
- Lightweight application with no external dependencies.
- Jenkins pipeline provides a starting point for automation.

## 4. Limitations
- Timetable entries cannot be edited through the interface.
- No subject addition or deletion functionality.
- No responsive styling for mobile devices.
- No local data persistence.
- Jenkins build and deployment stages are basic placeholders.
- No automated browser or HTML validation tests.

## 5. Product Improvement Opportunities
1. Responsive timetable design.
2. Custom timetable editor.
3. LocalStorage persistence.
4. Subject validation.
5. JSON import and export.
6. Improved accessibility.
7. Print-friendly timetable.
8. Better error and success messages.
9. Improved Jenkins pipeline.
10. Automated HTML validation.
11. Browser-based testing.
12. README documentation.
13. Better mobile navigation.
14. Multiple timetable support.
15. Search and filter functionality.

## 6. Three Proposed Features

### Feature 1: Responsive Timetable Design
Make the timetable readable on desktop, tablet and mobile screens using CSS media queries and responsive layouts.

### Feature 2: Custom Timetable Editor
Allow users to add, edit and delete subjects. Save changes using browser localStorage.

### Feature 3: Jenkins CI/CD Improvement
Improve pipeline validation, test the required project files and archive all application assets.

## 7. Product Experience Observations
The existing application is useful for displaying a fixed schedule but offers limited customization. The biggest opportunity is to make the timetable interactive while keeping the project simple and beginner-friendly.

## 8. Conclusion
The Weekly Timetable application can become more useful through responsive design, timetable editing and improved CI/CD automation. These improvements can enhance usability, maintainability and reliability.