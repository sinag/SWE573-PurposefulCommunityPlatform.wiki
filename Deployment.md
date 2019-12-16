# To run application locally
## Requirements
* Python 3.6
* pip
* virtualenv
* awsebcli
* PostgreSQL 11
## Steps
1) Set Up a Python Virtual Environment and Install Django
```bash
~$ virtualenv ~/pcp
```
2) Activate the virtual environment
```bash
~$ source ~/pcp/bin/activate
(pcp) ~$
```
3) Use pip to install Django
```bash
(pcp) ~$ pip install django==2.1.1
```
4) To verify that Django is installed, enter the following
```bash
(pcp) ~$ pip freeze
Django==2.1.1
...
```
5) Clone repository
```bash
git clone https://github.com/sinag/SWE573-PurposefulCommunityPlatform
```
6) Run PCP site locally with manage.py runserver.
```bash
(pcp) ~$ cd SWE573-PurposefulCommunityPlatform
(pcp) ~/SWE573-PurposefulCommunityPlatform$ python manage.py runserver
```
7) In a web browser, open http://127.0.0.1/ to view the site

# To deploy to AWS
## Requirements
* virtualenv
* awsebcli
## Steps
1) Activate your virtual environment.
```bash
~/SWE573-PurposefulCommunityPlatform$ source ~/pcp/bin/activate
```
2) Run pip freeze, and then save the output to a file named requirements.txt
```bash
(pcp) ~/SWE573-PurposefulCommunityPlatform$ pip freeze > requirements.txt
```
3) Initialize your EB CLI repository with the eb init command
```bash
~/pcp$ eb init -p python-3.6 pcp
Application pcp has been created.
```
4) Create an environment and deploy your application to it with eb create
```bash
~/pcp$ eb create pcp-env
```