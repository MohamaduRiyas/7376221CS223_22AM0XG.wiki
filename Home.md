Docker Commands Guide
1. Account Creation
Created the accounts.
2. Docker Desktop
Installed Docker Desktop.
3. Python Version Check
Checked the version of Python (Python 3).
Docker General Commands
docker version
Displays the Docker version information.


docker info
Provides detailed information about Docker's system-wide status.

docker --help
Shows the help information and available commands for Docker.

Docker Registry Commands
docker login
Prompts for username and password to authenticate with the Docker registry.
Example:

makefile
Copy code
Username:
Password:
Login Succeeded
docker logout
Logs out from the Docker registry.

docker search <img-name>
Searches for images on Docker Hub matching the specified name.