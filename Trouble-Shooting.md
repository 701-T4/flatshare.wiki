# Trouble Shooting
The Trouble Shooting Page records common problems encountered during development.

## Frontend Trouble Shooting

## Backend Trouble Shooting

### Node.js Process Fail to Kill
**Problem:**

While running `yarn run start:dev` locally on windows PowerShell, use `ctrl + c` to terminate the node process it does not terminate properly. An error of `Error: listen EADDRINUSE: address already in use :::3000` is raised at the next time of running the same command. 

![image](https://user-images.githubusercontent.com/65271856/156652561-051669d7-e870-4a85-a7f8-0e215f17da22.png)

**Solution:**

The preferred solution is simply to use Git Bash. If that fails, try the next solution below.

Kill it by running `taskkill /F /IM node.exe`. 

More detail please visit: https://stackoverflow.com/questions/4075287/node-express-eaddrinuse-address-already-in-use-kill-server

## Other Trouble Shooting