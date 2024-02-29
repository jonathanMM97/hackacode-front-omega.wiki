This is a guide for building this project in your local enviromment.

## 1. Install node.js

- Go to Node.js and download the [latest LTS version](https://nodejs.org/en/download/) of Node.js for your operating system.
- Run the installer.
- Once the installer has finished, open the terminal in your IDE and paste the following code to check that node was installed correctly: `node -v`. If all went fine, a version number will be shown.

>[!TIP]
>
>If something has gone wrong, try opening a new terminal in your IDE or relaunch the IDE instead.

## 2.Install dev enviromment
- Download `hackacode-front-omega`. For this:
  - Go to a folder location where you would like to have the project by using the terminal (You can use `cd <path>` to move though folders on the terminal. Where `.` means the actual folder and `..` the parent folder.
  - Run the following command: 'git clone git@github.com:jonathanMM97/hackacode-front-omega.git` to clone the project.
  - You should now be able to open the project with your favourite IDE!
- In the terminal, in the root directory for `hackacode-front-omega`, run `npm install` or `npm i` and wait for it to finish, it may take some time.

## 3.Run local dev server

To run TravelSation in your local enviroment, run `npm run dev` in the `hackacode-front-omega` root.
To terminate or suspend the local run, press `ctrl + c`.
You can access your TravelSation local build at `http://localhost:5173/` (in some cases, the port may be different).
If you make changes in config files or change the sidebar, you may need to terminate the run and relaunch in order to see the changes reflected.

If persistent errors occur in displaying the dev environment, it may be due to new dependencies in the project. If so, you need to run npm i again so that the project recognizes them.
