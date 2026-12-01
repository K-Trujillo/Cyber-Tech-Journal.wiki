# Class Lab 9-1
## Lab Description:
In this lab, we used Floci as a local AWS emulator for various Terraform purposes.

## Useful Commands:
- `git checkout -b [BRANCH NAME]`: Creates a new branch and checks out into it
- `git add .`: Adds any changes to be staged
- `git commit -m [MESSAGE STRING]`: Stages a commit to be pushed
- `git push -u origin [BRANCH NAME]`: Pushes all staged changes to the remote branch
- `terraform fmt -recursive`: Fixes formatting for all tf files recursively
- `git commit --allow-empty -m [MESSAGE STRING]`: Allows an empty commit

## Screenshots:
<img width="905" height="520" alt="d1a" src="https://github.com/user-attachments/assets/c4af12f6-2e86-46b0-a225-f1fbb9239d6d" />

<img width="1247" height="837" alt="d1b" src="https://github.com/user-attachments/assets/cea75bc9-ef7b-4671-abfa-07cabac6a488" />

<img width="1060" height="1025" alt="d2a" src="https://github.com/user-attachments/assets/1c270cfb-f1b9-482e-b7d6-59a8c6e169f6" />

<img width="1101" height="1017" alt="d3a" src="https://github.com/user-attachments/assets/0a7c9dc5-f224-4cf3-835d-33d25d47b9fe" />

<img width="1207" height="427" alt="d4a" src="https://github.com/user-attachments/assets/c2640837-cfa8-4525-853a-4640e3453c76" />

<img width="696" height="497" alt="d5a" src="https://github.com/user-attachments/assets/61e478e6-7928-4c38-9531-706690988f4c" />

<img width="1236" height="1062" alt="d5b" src="https://github.com/user-attachments/assets/59ad69df-739b-48cd-9104-3d5d50511fda" />

<img width="1130" height="177" alt="d5c" src="https://github.com/user-attachments/assets/d6a81612-99f6-4886-b83d-ad10741544e2" />

<img width="822" height="202" alt="d5d" src="https://github.com/user-attachments/assets/896f51c7-ad58-4194-b63f-ae47de48c587" />

<img width="847" height="397" alt="d5e" src="https://github.com/user-attachments/assets/a592ba6c-f408-4dd7-9521-7b3cc7e147c1" />

<img width="1017" height="731" alt="d5f" src="https://github.com/user-attachments/assets/317b4f3d-66a6-4d06-8939-df7f6886f562" />

<img width="1131" height="1005" alt="d6a" src="https://github.com/user-attachments/assets/17147bb7-6b49-4fd5-ae20-80581b08e9af" />

<img width="1120" height="451" alt="d6b" src="https://github.com/user-attachments/assets/110ee73e-4151-4bc9-9cf3-3737153f8080" />

<img width="652" height="877" alt="d6c" src="https://github.com/user-attachments/assets/704ed931-cbea-4d45-88cd-2d81f106795e" />

<img width="1115" height="507" alt="d6d" src="https://github.com/user-attachments/assets/d3d21717-753c-4d4c-996c-9f450bc03a6c" />

<img width="751" height="667" alt="d7a" src="https://github.com/user-attachments/assets/5eebbe98-fcfc-48d1-820e-32f82dca2027" />

<img width="817" height="652" alt="d7b" src="https://github.com/user-attachments/assets/f9024516-33d9-4d4d-a709-155c3633fc05" />

<img width="767" height="262" alt="d7c" src="https://github.com/user-attachments/assets/6eb30024-2cc1-45ec-8c68-98398d3c15fa" />

<img width="780" height="801" alt="d8a" src="https://github.com/user-attachments/assets/a566cb92-0433-4e72-829e-aa36c5a0f851" />

<img width="910" height="707" alt="d9a" src="https://github.com/user-attachments/assets/bd754a24-5e06-421d-9bf3-1e5ef5f13531" />

<img width="696" height="790" alt="d9b" src="https://github.com/user-attachments/assets/f9989433-b1ac-41a7-8994-359090555288" />


## Issues Encountered:
The issues encountered while working the pipeline introduced me to diagnosing and solving problems in Github Actions. Each failure taught me to look at the specific points that were flagged. Often, at a point that breaks there will be an error message that'll often give a clue as to what occurred. As an example, order is important in the case of the lambda package being placed after apply. Because it was after the application, the zip file didn't exist and couldn't be used, throwing an error. By putting it in the correct order, it solved the issue and was able to be ran correctly.

One unique issue I faced however had to do with the setup of my repository in general. I organize all my work into individual directories, however, the base commands in the YAML file for the Github Actions setup does not account for that. So I had to adjust all of the commands to instead go into the directory made for the lab to execute the commands in them properly without breaking. When I did this, I had no issues continuing with the lab.