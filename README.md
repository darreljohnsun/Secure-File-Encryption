# Secure-File-Encryption
ecure File Encryption Tool
1. Project Overview

A Python application for securely encrypting and decrypting files using AES encryption. The app features a GUI built with Tkinter, supports exception handling, and is easy to use for users who need to protect sensitive files.

2. Features

AES-256 encryption/decryption of files

User-friendly Tkinter GUI

Error and exception handling for invalid files or keys

Cross-platform (Windows, Mac, Linux with Python)

3. Installation

Clone the repository

git clone https://github.com/your-username/Secure-File-Encryption.git
cd Secure-File-Encryption


Create and activate a virtual environment

python -m venv venv
# On Windows Command Prompt
venv\Scripts\activate
# Or PowerShell
.\venv\Scripts\Activate.ps1


Install dependencies

pip install -r requirements.txt

4. Usage

Run the GUI application:

python encrypt_gui.py


Select a file to encrypt or decrypt, enter a secure key, and click the corresponding button.

Encrypted files will be saved with a .enc extension, decrypted files will restore the original content.
