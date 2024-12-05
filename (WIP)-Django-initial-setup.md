### Check also this tutorial on how to activate virtual env and install packages in it
https://packaging.python.org/en/latest/guides/installing-using-pip-and-virtual-environments/

### Prerequisites
1. Install Python3
   1. See: [Python Downloads](https://www.python.org/downloads/)
2. Install pip (and or update it)
   1. See : [PIP Installation](https://pip.pypa.io/en/stable/installation/)

### Test Python and pip
```bash
python --version
pip --version
```

### Django Project Creation

#### Initialize virtual env

```bash
pip install virtualenv
python3 -m venv env
source bin/activate
```

#### Django initialization

```bash
pip install django
django-admin startproject billova
cd billova
```

#### Create superuser

```bash
#is used to apply database migrations.
# Migrations are a way of propagating changes you make to your Django models
# (adding a field, deleting a model, etc.) into your database schema.
python3 manage.py migrate
# A superuser is a special user with all permissions, typically used for administrative purposes.
python3 manage.py createsuperuser
    - username
    - email (optiona)
    - pwd
```

#### Test Django and the superuser

- Log in to:
  - `http://127.0.0.1:<Port>/admin/login`

### Virualenv Setup with preinstalled packages in requirements.txt

[Creating a virtualenv with preinstalled packages as in requirements.txt](https://stackoverflow.com/questions/41427500/creating-a-virtualenv-with-preinstalled-packages-as-in-requirements-txt)

1. Clone Repo

   ```bash
   git clone https://github.com/bennilic/Billova.git
   ```

2. Switch to Cloned Repo

   ```bash
   cd billova
   ```

3. (if you don't already have virtualenv installed)

   ```bash
   pip install virtualenv
   ```

   Update pip if needed

   ```bash
   pip install --upgrade pip
   ```

4. To create your new environment (called 'env' here)

   ```bash
   python -m virtualenv env
   ```
4.1 If this doesn't work try:

   ```bash
   python -m venv env
   ```
5. To enter the virtual environment

   - For Mac/Linux

     ```bash
     source env/bin/activate
     ```

   - For Windows

     ```powershell
     .\env\bin\Activate.ps1
     ```

6. To install the requirements in the current environment

   - Mac/Linux

   ```bash
   pip install -r requirements.txt
   ```

   - Windows

   ```bash
   pip install -r requirements.txt
   ```

## Troubelshooting

### Break Lines CRF vs LF

Please set this command in your global git configuration to not cause problems with CRF or LF Line Break types.
See: [Difference between CR+LF, LF, and CR line break types](https://stackoverflow.com/questions/1552749/difference-between-cr-lf-lf-and-cr-line-break-types)

```bash
git config --global core.autocrlf true
```

### Path

#### Set the Path for python or pip
Assuming your virtual environment is located at C:\Users\<YourUsername>\PycharmProjects\billova\env, the Scripts folder would be at:
```bash
C:\Users\<YourUsername>\PycharmProjects\billova\env\Scripts
```

Set the PATH environment variable permanently:

Windows
```bash
setx PATH "%PATH%;C:\Users\<YourUsername>\PycharmProjects\billova\env\Scripts"
```
Verify the setup:
* Open a new Command Prompt window (to ensure the changes take effect) and check if the path was added successfully:
```bash
echo %PATH%
```
