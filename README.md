# Ansible Nginx Website Deployment
This project uses Ansible to automate the deployment of a static website across multiple AWS EC2 instances.

## Overview
This project uses Ansible to:
- Install Nginx on multiple AWS EC2 instances
- Start and enable the Nginx service
- Copy static website files to Nginx web root
- Deploy a static website to all managed AWS EC2 instances simultaneously

## Project Structure
ansible-nginx/ 
├── ansible.cfg 
├── inventory.txt 
├── playbook.yaml 
└── files/ 
    └── website/
├── README.md

## Website Files
The static website files are stored in:
files/ 
└── website/ 
├── index.html 
├── images/ 
├── *.css 
└── *.js

## Prerequisites
- AWS EC2 instances
- Amazon Linux
- Ansible installed on the control node(Master-server)
- SSH key pair for remote access to managed hosts
- A static website (HTML, CSS, JavaScript, images) stored in the files/website/ directory
- Security groups allowing: SSH (port 22) and HTTP (port 80)

## Run the Playbook
ansible-playbook playbook.yaml -i inventory.txt

## Verify Deployment
ansible webservers -a "systemctl status nginx"

Open the public IP address of each managed server in a browser to view the website.