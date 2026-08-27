# Ansible Error Handling

This project demonstrates how to handle task failures and control task execution using Ansible error handling mechanisms.

## 🚀 What This Project Demonstrates

- Handling failed tasks using `ignore_errors`
- Using `register` to store task output
- Checking task results using conditions
- Installing Docker when Docker is not already installed
- Updating APT package cache
- Using loops for package management
- Using Ansible `debug` to inspect task output

## 🛠️ Technologies Used

- Ansible
- Ubuntu Linux
- AWS EC2
- SSH
- YAML

## 📁 Project Structure

```text
ansible-error-handling/

📚 Concepts Practiced
ignore_errors
register
when
loop
debug
apt
command
Error handling in Ansible
Conditional task execution

🎯 Objective

The goal of this project is to understand how Ansible behaves when tasks fail and how failures can be handled to continue automation safely.

👨‍💻 Author

Ashish Pandey

Learning and building with Ansible, AWS, Linux and DevOps.
│
├── inventory.ini
└── main.yaml
