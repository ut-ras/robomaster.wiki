# Setting up the repository
The following tools will be needed for our project:
* [VS Code](https://code.visualstudio.com/): a extensible code editor and IDE. This is where you will spend most of your time while working on the project. It has a ton of useful functionality built-in, and there is a large library of extensions which make our workflows easier.
* [Git](https://git-scm.com/): an open-source industry standard tool for version control. Git allows us to keep track of changes we make, handle conflicts when multiple people edit the same files, and organize our work into units called "branches".
* [Podman Desktop](https://podman-desktop.io/): an open-source container manager, similar to Docker. Containers allow us to package all of our project's dependencies into a neat little box and install them in one go. This saves you the hassle of having to manually install everything, and saves you from cluttering your system with various installations.

_Note: While VS Code is strongly preferred for consistency, other IDEs like vim can be used if you prefer. They will require more work on your part to set up, so keep that in mind, and feel free to contact a firmware lead for help._

Once you're ready, please follow these steps to setup the project on your local machine:
* Install the tools listed above. For Podman Desktop, follow [these instructions](https://podman-desktop.io/docs/installation) for your OS, and ensure Podman is running before continuing.
* Download the [Dev Containers](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers) extension for VS Code.
* Open VS Code's settings (Ctrl+Comma), then find `Dev Containers: Docker Path` and set it to `podman`.
* Clone the repository. You can do this in VS Code by opening the command palette (F1), searching for "Git Clone", and entering `https://github.com/ut-ras/robomaster` for the URL. Alternatively, open a terminal and run `git clone https://github.com/ut-ras/robomaster` in the directory of your choice.
* Open the new `robomaster` repository folder in VS Code.
* Setup and launch the container. Click `Reopen in Container` when prompted, or find `Dev Containers: Reopen in Container` in the command palette (F1).
* Try building the project with `Tasks: Run Build Task` or (Ctrl+Shift+B). Select a robot type and wait for compilation to finish. Once it is complete, you should see a message like `scons: done building targets.`
* When opening the project in the future, make sure Podman is running and use the Dev Container in VS Code.

Done! Everything is now set up and you're ready to start developing :tada: :tada:

If you run into any issues along the way, feel free to reach out in the #firmware channel on Discord.