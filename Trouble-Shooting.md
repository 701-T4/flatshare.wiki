# Trouble Shooting
The Trouble Shooting Page records common problems encountered during development.

## Frontend Trouble Shooting

## Backend Trouble Shooting

---

### Node.js Process Fail to Kill
**Problem:**

While running `yarn run start:dev` locally on windows PowerShell, use `ctrl + c` to terminate the node process it does not terminate properly. An error of `Error: listen EADDRINUSE: address already in use :::3000` is raised at the next time of running the same command. 

![image](https://user-images.githubusercontent.com/65271856/156652561-051669d7-e870-4a85-a7f8-0e215f17da22.png)

**Solution:**

The preferred solution is simply to use Git Bash. If that fails, try the next solution below.

Kill it by running `taskkill /F /IM node.exe`. 

More detail please visit: https://stackoverflow.com/questions/4075287/node-express-eaddrinuse-address-already-in-use-kill-server

---

### Database fail to connect
**Problem:**

An error message `Unable to connect to the database` shows up in the MongooseModule 

![image](https://user-images.githubusercontent.com/65271856/157164714-330d9418-64e8-48f5-901b-a9359c69299c.png)

**Solution:**

Here is a checklist of solving this problem

* Install MongoDB : [Install on Windows](https://docs.mongodb.com/manual/tutorial/install-mongodb-on-windows/), [Install on MacOS](https://docs.mongodb.com/manual/tutorial/install-mongodb-on-os-x/), [Install on Linux](https://docs.mongodb.com/manual/administration/install-on-linux/)

* Configure `.env.development` and `env.production` file
  1. Change your directory to the backend folder. (Suppose the root of the project is your platform folder) For instance, I am currently in `D:\GitHub\701-T4\platform`. I will need to run `cd packages/backend`
  2. Set up the development and production environment by running these two commands
    * `cp ./.env.development.template ./.env.development`
    * `cp ./.env.production.template ./.env.production`

More details please visit: [Backend ReadMe](https://github.com/701-T4/platform/tree/main/packages/backend#readme)

---

### Backend Fail to start in docker

**Problem:**

An error was raised when starting the backend in docker saying `Ports are not available`

![image](https://user-images.githubusercontent.com/65271856/157167122-4dc52d86-c1fa-4893-83b8-710f2bb0574a.png)

**Solution:**

This could be caused by not terminating node.js process properly in previous local development. Please try the solution at [Node.js Process Fail to Kill](#nodejs-process-fail-to-kill)

---

## Other Trouble Shooting