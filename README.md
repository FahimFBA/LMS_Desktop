# LMS Desktop

> [!IMPORTANT]
> **This repository is archived and no longer maintained.** It is kept as a read-only reference. No further features, bug fixes, or security updates will be released, and issues and pull requests are closed to new activity. You are welcome to fork it.

A desktop application that lets the faculties, students and admin to interact with their privilege and responsibilities.

A video demonstration is available [here](https://www.youtube.com/watch?v=S84QZHBzVUI).

## Features

- Admin, Faculty & Student Login
- Admin can add, edit, delete faculties and students
- Faculty can add, edit, delete courses and students
- Student can view courses and enroll in courses
- Faculty can add tasks and students can submit tasks
- Faculty can add grades and students can view grades
- Faculty & Student can view their profile
- Students can chat with multiple students, but the faculty needs to approve the chat request for group chat
- Students get notifications when a new task is arrived in the LMS
- Everyone gets secured personal storage
- Has nice calculator application in it that can be detached and use separately as well.

## Installation


> [!NOTE] 
> **For Server, `ChatServer.java`. For Client, `ChatClient.java`.**
> 
> VM option - `--module-path "C:\Program Files\Java\javafx-sdk-17.0.6\lib" --add-modules javafx.controls,javafx.fxml`
> 
> Or, use **Allow Multiple Instances** in VS Code like below. For it, run `ChatClient.java`. Go to `Run` > `Edit Configurations...` >  
>
> ![allow multiple instance](./img/allowmultipleinstance.png)

- Install JDK 19 or newer.
- Clone the repository `git clone https://github.com/FahimFBA/LMS_Desktop.git`
- Open it in VS Code or IntelliJ IDEA as a Maven project. Recommending the IntelliJ IDEA.
- Let Maven download the dependencies declared in `pom.xml`, or run `./mvnw compile` (`mvnw.cmd compile` on Windows). Do not use the JAR files in the `lib` folder: they are outdated and some have known vulnerabilities.
- Import the database `sql` from `src/resources/database/student_signup.sql` to any client. I prefer MySQL Workbench. The application connects to `localhost` as user `root` with password `root`.
- Run `src/main/java/com/lms/lmsdesktop/MainApplication.java` to launch the application.
- Have fun!

## Security Notes

This is a student project meant for learning and local demos. Do not deploy it or use it with real data. These limitations remain in the archived version:

- User passwords are stored and compared in plain text.
- The database credentials and the admin login are hardcoded in the source.
- The chat traffic is not encrypted, and chat users are not authenticated.

## Technologies

- Java
- JavaFX
- A little bit of CSS
- MySQL Database


## Screenshots

- Main LandingPage/Homepage

![main landing page](./img/landing.png)

- Student Portal's LandingPage/Homepage

![student portal homepage](./img/studentportal.png)

- Faculty Portal's LandingPage/Homepage

![faculty portal homepage](./img/facultyportal.png)

- Admin Portal's LandingPage/Homepage

![admin portal homepage](./img/adminportal.png)

- Wrong Credentials (separate warning window)

![wrong credentials](./img/wrong_credentials.png)

- Faculty LMS (During hidden sidebar)

![faculty lms during hidden sidebar](./img/facultylms_hiddensidebar.png)

- Faculty LMS (During enabled sidebar)

![faculty lms during enabled sidebar](./img/facultylms_enabledsidebar.png)

- Faculty Course View

![faculty course view](./img/facultycourseview.png)

- Faculty Course Content Update

![update course content 1](./img/update1.png)

![update course content 2](./img/update2.png)

- Faculty Course Content Add (I purposely added some gibberish content here. Don't worry! In the next step, I will delete them, and I will also show you whether the delete content feature is working or not!)

https://github.com/FahimFBA/LMS_Desktop/assets/64195132/b3bf25b0-d1be-4062-9579-28e16acc01fb

- Faculty Course Content Delete

https://github.com/FahimFBA/LMS_Desktop/assets/64195132/6fc0b8cf-65db-45d6-a54c-a116eec88aa6


- Faculty Slider

https://github.com/FahimFBA/LMS_Desktop/assets/64195132/148df098-499e-47b6-bc29-32fffdaf92a5


- A nice standalone calculator integrated to LMS Desktop

https://github.com/FahimFBA/LMS_Desktop/assets/64195132/70c8b435-04bc-4e43-8442-9fd2a633acb5

- Chat System (The teacher must need to start the server so that the students can chat among them. Teacher can see all the chat so that they are not cheating during the exams! The teacher can generate the event log as `.xlsx` file.) - ***TCP based Chat System has been applied here!***

https://github.com/FahimFBA/LMS_Desktop/assets/64195132/daf16b3e-811d-4cf7-a29c-9874df23f1eb

The `.xlsx` file generated in the above video is right [here](./eventLogs/eventLogs_2024-05-31-11-30-33.xlsx).


- Student Signup

![studentsignup](./img/studentsignup.png)

- Student Signup Successful Window

This window gets displayed if the user's new account gets created successfully.

https://github.com/FahimFBA/LMS_Desktop/assets/64195132/2a299a68-2f96-48e3-b6b1-2f140073848b


- Student Signup Fail Window

This window gets displayed if the user do something wrong during the creation of the account (i.e, The password does not match in the `Retype Password` section, etc.)

![student signup failed](./img/studentsignupfailed.png)

- Student Course View

https://github.com/FahimFBA/LMS_Desktop/assets/64195132/6cc338b8-5e07-4ffd-943a-042ffeb97f9c

- Admin Handles Students

https://github.com/FahimFBA/LMS_Desktop/assets/64195132/48281266-36c2-4a76-af8b-b4d5844db7f7

- Admin Handles Faculties

https://github.com/FahimFBA/LMS_Desktop/assets/64195132/67de0afd-cbd0-4e67-b619-d2b0774fedd3


## Team Members

- [Md. Fahim Bin Amin](https://github.com/FahimFBA) - Team Leader
- [Israt Jahan Khan](https://github.com/IsratIJK)
- [Sifat Ullah Adnan](https://github.com/SifatAdnan9)