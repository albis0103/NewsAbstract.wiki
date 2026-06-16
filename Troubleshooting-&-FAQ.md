# Troubleshooting & FAQ
This page documents the most common challenges and solutions encountered during the development and deployment of the SecOps News System. It serves as a reference for future maintenance.

## Docker install trouble on windows
**Q1** : C:\ProgramData\DockerDesktop must be owned Trouble
Ans:remove old directory, re-execute Docker-Desktop-Installer from Administrator permission
```
Remove-Item -Recurse -Force "C:\ProgramData\DockerDesktop"
cd "$env:USERPROFILE\Downloads"
Start-Process 'Docker Desktop Installer.exe' -Verb RunAs
```

## Java Dispatcher (Email Dispatching) Issues
 **Q1** : The application logs hang at "preparing send email to..." and stop responding.
Root Cause Analysis: This is typically caused by incomplete mail construction logic in Spring Boot, where the system attempts to send an email object before it is fully initialized.<br>
 **Solution** : Inspect your Service layer code. Ensure that you have specified a recipient using message.setTo() and that the final execution command mailsender.send(message) is properly included.<br>

 **Q2** : The system displays "sent successfully," but no email is received in my actual inbox.
Root Cause Analysis: This is expected behavior. The development environment's application.properties is configured to use Mailtrap as a sandbox testing server.

 **Solution** : Mailtrap intercepts all test emails to prevent them from being sent to real users. Please log in to your Mailtrap Web Dashboard to view your test emails in the dedicated inbox. For production deployment, replace the SMTP settings with your organization’s official mail server.

## n8n & Python Analyzer Integration Issues
 **Q3** : When running a Python node, n8n repeatedly throws the error: The connection cannot be established, this usually occurs due to an incorrect host (domain) value.
Root Cause Analysis: This is a "Red Herring" error in n8n. When n8n invokes an external Python virtual environment, it may hide the underlying cause if the Python process crashes. In this project, the discrepancy between successful terminal tests and n8n failures is usually because the specific virtual environment (venv) called by n8n lacks the necessary packages to connect to MongoDB Atlas.<br>
 **Solution** :
Open your terminal (Command Prompt or PowerShell) and manually install the required packages into that specific virtual environment. You must ensure that both pymongo and dnspython (required for resolving mongodb+srv:// URIs) are installed:

PowerShell
```
"C:\Users\jasonwu\Desktop\Internship\venv\Scripts\python.exe" -m pip install pymongo dnspython
```
(Note: Replace the path above with the actual location of the python.exe in your virtual environment). Once installed, n8n will be able to connect to the database and complete the task successfully.