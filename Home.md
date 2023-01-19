Welcome to the hidden village wiki! Here are the basic documentation elements that are needed to understand this project:

# About this project
## Theoretical Framework
## Storyline

# Getting started
## Booting the environment from scratch
On non-window machines, follow the instructions on the [repo README](https://github.com/UW-MAGIC-lab/hidden_village).

### Installation gotchas
Using WSL on Windows:
[Follow the instructions to set up WSL on windows](https://docs.microsoft.com/en-us/windows/wsl/setup/environment). 
Once finished, install NVM, node and yarn as suggested in ReadMe with WSL.  
Clone the repo with <code>$ git clone \<Paste SSH Here\></code> without using **sudo** to avoid [Error: Permission denied (publickey)](https://docs.github.com/en/authentication/troubleshooting-ssh/error-permission-denied-publickey).  
Also see [using VS Code for editing and debugging with WSL](https://docs.microsoft.com/en-us/windows/wsl/tutorials/wsl-vscode).

# Deployment Processes
This project utilizes a CI hook to deploy each new commit checked into the `main` branch to Netlify.