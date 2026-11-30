# Class Lab 9-1
## Lab Description:
In this lab, we used Floci as a local AWS emulator for various Terraform purposes.

## Useful Commands:
- `terraform init`
- `terraform plan -var ["VARS=VAR"]`
- `terraform apply -var ["VARS=VAR"]`
- `terraform destroy -var ["VARS=VAR"]`
- `terraform validate`: Validates your files before running
- `terraform plan`
- `terraform apply -auto-approve`: Automatically approves a Terraform configuration when ran
- `sudo docker compose up -d`: Sets up a docker image
- `curl [HTTP ADDR]`: Gets information from a site
- `terraform state list`: Lists which objects are in state
- `aws dynamodb list-tables --endpoint-url [URL]:[PORT]`: Lists DynamoDB tables
- `terraform state show [INSTANCE STATE]`: Shows information from a specific instance state
- `aws ec2 describe-instances --endpoint-url [URL]:[PORT]`: Inspect with the AWS CLI pointed at floci
- `docker port [INSTANCE ID]`: Shows the port that the instance is running on
- `terraform output [OUTPUT]`: Outputs a variable defined in the main.tf file

## Screenshots:

<img width="1885" height="90" alt="d0a" src="https://github.com/user-attachments/assets/252ea874-87f3-4e58-8ef4-549fcf74f7f9" />

<img width="730" height="261" alt="d0b" src="https://github.com/user-attachments/assets/2de8b59c-4165-44b8-b9b8-e9b2e76e32f9" />

<img width="672" height="1035" alt="d1a" src="https://github.com/user-attachments/assets/4138d08b-4082-42dd-910b-2be32606dac5" />

<img width="1151" height="377" alt="d2a" src="https://github.com/user-attachments/assets/f03b2dc3-639b-487f-b5dd-dbe8f8f3336b" />

<img width="1271" height="707" alt="d3a" src="https://github.com/user-attachments/assets/08da5080-92b0-464f-b34e-3518712357b4" />

<img width="1556" height="242" alt="d3b" src="https://github.com/user-attachments/assets/e503f2da-e3ed-429e-a3ac-452b41c6d02e" />

<img width="1537" height="720" alt="d3c" src="https://github.com/user-attachments/assets/9691d50a-dd18-41a4-8003-9f7543004f8f" />

<img width="1537" height="720" alt="d4a" src="https://github.com/user-attachments/assets/aeec6e76-5fef-4d50-934b-643000ff23d2" />

<img width="1887" height="120" alt="d4b" src="https://github.com/user-attachments/assets/dedfb5e1-7d01-46e2-a466-6771657ff89f" />

<img width="840" height="422" alt="d4c" src="https://github.com/user-attachments/assets/6dc5040b-90e2-425b-b81d-0193aa82e788" />

<img width="1892" height="607" alt="d4d" src="https://github.com/user-attachments/assets/f46486ea-07bd-4526-bab1-4041b478f5ba" />

<img width="1787" height="490" alt="d4e" src="https://github.com/user-attachments/assets/0ccc6615-dae5-4762-a9b5-52b129eaac86" />

<img width="1607" height="832" alt="d5a" src="https://github.com/user-attachments/assets/7ce84dc5-d329-41f3-bc8c-09869d89ba0f" />

<img width="1891" height="705" alt="d5b" src="https://github.com/user-attachments/assets/9654c675-ce9f-4c00-b063-d68f9d7f708a" />

<img width="1892" height="486" alt="d6a" src="https://github.com/user-attachments/assets/41a83bd3-3513-49f8-a88a-5fd8868b5fed" />


## Issues Encountered:
I encountered one issue when initially setting up the lab. I had put the ports in the Docker YAML file as `4569:4569` & `7004:7004` instead of `4569:4566` & `7004:7001`. This was causing connection issues with Docker, and was preventing the Terraform file from loading correctly (it was taking almost two hours to complete and throw an error).