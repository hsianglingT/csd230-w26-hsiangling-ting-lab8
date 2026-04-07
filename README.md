# Bookstore Mobile Application

## Introduction
This framework provides a complete full-stack application for a digital bookstore, featuring a Spring Boot REST API backend and a Flutter frontend. It includes all the necessary code to manage an inventory of books, magazines, and audiobooks, as well as a shopping cart experience. The backend is secured using JSON Web Tokens (JWT) for authentication and authorization. The frontend is built with Flutter, allowing for a responsive and modern user interface.

## Local Development: Running the Application
- Backend: Spring Boot REST API -> Open IDE run the `Application` class
- Frontend: Flutter -> Open Android Studio, open the `frontend` folder as a separate project, and run the Flutter app on an emulator or physical device.
  - If not using an emulator, make sure to update the base URL `_baseUrl` in the `mobile\lib\services\api_service.dart`

## Test accounts
- Admin: `admin` / `admin`
- User: `user` / `user`
- Or register a new account through the frontend registration page.


## Screenshots
### Bookstore Login Page
![img.png](images/img.png)

### Bookstore Home Page - Admin's view
![img_1.png](images/img_1.png)

### Bookstore Home Page - User's view
![img_2.png](images/img_2.png)

### Bookstore Cart Page
![img_3.png](images/img_3.png)

### Bookstore Orders Page
![img_4.png](images/img_4.png)

### Bookstore Add Page (Admin only)
![img_7.png](images/img_7.png)

### Bookstore Edit Page (Admin only)
![img_5.png](images/img_5.png)

### Bookstore Delete Page (Admin only)
![img_6.png](images/img_6.png)