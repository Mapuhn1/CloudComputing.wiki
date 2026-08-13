# Launching an instance with the console wizard (AWS)

VPC subnet ID

<img width="556" height="130" alt="image" src="https://github.com/user-attachments/assets/c61a499f-b53a-4edb-8d09-2d72af27bb54" />

Added SSH and HTTPS security groups which only allow traffic from my IP

<img width="825" height="551" alt="image" src="https://github.com/user-attachments/assets/38699e40-2f56-45ff-94f4-ddd936f0d2d5" />

Using Key authentication

**When launching GitBash, make sure to be in the same folder where you have your key pair file saved**

<img width="532" height="31" alt="image" src="https://github.com/user-attachments/assets/a331202e-ecf6-46eb-a34d-74e1cc162741" />


Or connecting with Putty

<img width="546" height="193" alt="image" src="https://github.com/user-attachments/assets/664659f8-8367-4368-8d84-0eb26695e5f2" />

## Step 3: Query the instance metadata service

Get a session token (valid 6 hours)
TOKEN=$(curl -sX PUT "http://169.254.169.254/latest/api/token" \
-H "X-aws-ec2-metadata-token-ttl-seconds: 21600")

Queried attributes, presenting the token each time

<img width="549" height="307" alt="image" src="https://github.com/user-attachments/assets/8f83337d-ef46-4cd7-b52f-69f8b1e54f05" />

Ran `ip -4 addr show` to confirm that the OS cannot see its own public address 

<img width="540" height="123" alt="image" src="https://github.com/user-attachments/assets/87854d92-6984-4c94-a719-47d97529fb5c" />

The root device

<img width="325" height="106" alt="image" src="https://github.com/user-attachments/assets/29407369-274b-4764-91ef-fead86e3ae95" />

## Step 4: Checked the AWS version

<img width="563" height="54" alt="image" src="https://github.com/user-attachments/assets/b0432312-a2ea-4963-8fb0-fe04f335a5bb" />

## Step 5: Give the CLI your credentials

Made aws directory and credentials file

<img width="424" height="35" alt="image" src="https://github.com/user-attachments/assets/31293338-99cf-4992-82d2-271092f91192" />


Set the region in the config file

<img width="408" height="92" alt="image" src="https://github.com/user-attachments/assets/82a8ac94-7b96-485d-9c98-546fe5a83e2c" />

Confirmed the CLI is authenticated 

<img width="496" height="116" alt="image" src="https://github.com/user-attachments/assets/7c3f2076-cca5-4d6f-8fc5-de89163e8a7d" />

## Step 7: Read your instance’s attributes back a third way

<img width="421" height="392" alt="image" src="https://github.com/user-attachments/assets/bd262d66-02c4-4491-a82e-2bd2bd3a7be8" />

Checked the policies showing my lab access

<img width="467" height="84" alt="image" src="https://github.com/user-attachments/assets/7acd28f8-9e1c-4b77-8428-b253d46ae652" />

## Retrieved a policy document with the CLI

<img width="567" height="206" alt="image" src="https://github.com/user-attachments/assets/03f55bef-5dc3-4262-8404-54d94110a196" />

## Step 8: Created a key pair

<img width="418" height="86" alt="image" src="https://github.com/user-attachments/assets/a88de3f6-3023-43cc-986a-0726bea036a3" />

## Step 9: Find a current Amazon Linux AMI ID

<img width="416" height="185" alt="image" src="https://github.com/user-attachments/assets/790df652-18ca-498d-a3b2-32c7dd6a4b86" />

## Step 10: Launch the instance via the CLI

```bash

[ec2-user@ip-172-31-43-150 ~]$ aws ec2 run-instances   --image-id  ami-0bdc7d025135d7b49   --instance-type t3.micro   --key-name ab12-labkey   --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=ab12-cli-web}]'   --query 'Instances[0].InstanceId'   --output text


i-093334dd447ea8364
```


Confirmed there was another instance running 

<img width="826" height="65" alt="image" src="https://github.com/user-attachments/assets/c7679ecb-7706-4f8b-af9b-6820c52854a3" />

## Step 11: Check instance status and get its public IP

** Make sure to use the instance id just created above**

<img width="584" height="44" alt="image" src="https://github.com/user-attachments/assets/f6e45cc6-2005-44fb-9770-0433779e8c5e" />

## Step 12: Find your public IP and create a scoped security group

Curled to check ip

<img width="497" height="42" alt="image" src="https://github.com/user-attachments/assets/e933a172-30e2-4392-a8b0-7877fd468db0" />

Created a scoped security group

<img width="464" height="98" alt="image" src="https://github.com/user-attachments/assets/3fdd7d68-5ea3-4735-9615-51e93677d808" />

<img width="585" height="279" alt="image" src="https://github.com/user-attachments/assets/016a6396-0d11-46f2-be08-bc54b7abc55f" />

## Step 13: Attach the security group to your instance

<img width="471" height="63" alt="image" src="https://github.com/user-attachments/assets/ea66684d-c99a-4022-9074-bde287a4a90b" />

## Step 14: Connect over SSH

## Step 15: Tear everything down

<img width="529" height="220" alt="image" src="https://github.com/user-attachments/assets/6dbfdbae-9cc3-403c-940c-99bfa3976bc5" />
