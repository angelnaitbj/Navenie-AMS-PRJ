# Navenie-AMS-PRJ
ICONIC UNIVERSITY PROJECT CAPSTONE

# NAVENIE AMS (Academic Management System)

![NAVENIE AMS](https://img.shields.io/badge/Version-1.0-blue)
![Python](https://img.shields.io/badge/Python-3.x-green)
![Flask](https://img.shields.io/badge/Flask-3.x-black)
![SQLite](https://img.shields.io/badge/SQLite-Database-blue)
![License](https://img.shields.io/badge/License-MIT-yellow)

## Overview

🎓 NAVENIE AMS v1.0 – Initial Stable Release
NAVENIE AMS (Academic Management System) is an offline, standalone school management solution developed to simplify academic administration and improve operational efficiency in educational institutions.

The system provides tools for managing student information, academic records, examination results, staff records, payment records, and other essential school administrative activities.

NAVENIE AMS consists of two applications:

NAVENIE AMS Desktop Application: A standalone Windows application for school administration.

NAVENIE AMS Parent Result Checking Portal: A Flask-based web application that allows parents and guardians to access students' examination results through a web browser.

Official GitHub Repository:
https://github.com/angelnaitbj/Navenie-AMS-PRJ

Latest Software Version: Visit the repository's Releases section, open the latest published release, and download the available software from its Assets section.

01 | ✨ System Features
🖥️ 1.1 NAVENIE AMS Desktop Application
Student Registration and Record Management

Examination Result Management

Continuous Assessment Entry

Automatic Grade Calculation

Student Search and Filtering

Academic Session and Term Management

User Authentication

PDF Result Printing

Excel Export

Local SQLite Database

Backup and Restore Support

🌐 1.2 Parent Result Checking Portal
Parent Login

Student Information Dashboard

Academic Session and Term Selection

Examination Result Viewing

Result Sheet Download

Result Sheet Printing

Responsive Web Interface

Flask Backend Integration

Session-Based Authentication

02 | 🛠️ Technologies Used
Technology | Purpose -- | -- Python | Core application development Tkinter | Desktop graphical interface Flask | Parent Result Portal backend SQLite3 | Database management HTML5 | Web page structure CSS3 | Web page styling JavaScript | Frontend interaction Bootstrap 5 | Responsive interface ReportLab | PDF report generation OpenPyXL | Excel export Pillow | Image processing PyInstaller | Windows executable packaging
03 | 📦 Installation and Setup
3.1 Download the Software
Visit the official NAVENIE AMS GitHub repository.

Click the Releases section.

Open the latest published release.

Download the available installation package and application files from the release's Assets section.

Extract the downloaded files if necessary.

Official Repository:
https://github.com/angelnaitbj/Navenie-AMS-PRJ

3.2 Install the Desktop Application
Locate NAVENIE_AMS_Setup.exe.

Double-click the installer.

Follow the installation instructions.

Complete the installation.

Launch NAVENIE AMS from the installed application shortcut.

3.3 Default Administrator Login
The initial administrator credentials supplied with the application are:

Username: admin
Password: admin
Security Recommendation: Change the default administrator password immediately after the first successful login, where the Change Password feature is available. Do not retain default credentials in a production environment.

3.4 Parent Result Portal Executables
The NAVENIE AMS v1.0 release includes two separate executable versions of the Parent Result Checking Portal.

Both executables are already compiled and provided with the release. Users can select the appropriate version depending on their intended access environment.

Executable | Server Configuration | Intended Purpose -- | -- | -- NAVENIE AMS.exe | 127.0.0.1:5000 | Local feedback, development, demonstration and testing NAVENIE AMS Open Server.exe | 0.0.0.0:5000 | Network access through available network interfaces
Remember:

NAVENIE AMS.exe is intended for local feedback and testing.

NAVENIE AMS Open Server.exe is the included network-enabled version.

0.0.0.0 is a listening address, not a browser destination.

Other devices on the school network should use the hosting computer's actual IPv4 address.

WAN access requires additional network and production deployment configuration.

The hosting computer must remain powered on and the portal service must remain running.

Remember:

NAVENIE AMS.exe is intended for local feedback and testing.

NAVENIE AMS Open Server.exe is the included network-enabled version.

0.0.0.0 is a listening address, not a browser destination.

Other devices on the school network should use the hosting computer's actual IPv4 address.

WAN access requires additional network and production deployment configuration.

The hosting computer must remain powered on and the portal service must remain running.

4.5 Rebuilding the Parent Result Portal from Source Code
Users who want to modify the Flask backend, change the server configuration or create a new executable can rebuild the application from the project source code.

Official GitHub Repository:
https://github.com/angelnaitbj/Navenie-AMS-PRJ

A. Locate the Source Code
Open the official GitHub repository.

Click the Code button.

Select Download ZIP, or clone the repository.

Extract the downloaded ZIP file.

Open the extracted Navenie-AMS-PRJ project folder.

Locate and open the AMS Result Checking folder.

Navigate to the Parent Result Portal source-code directory.

B. Locate the Flask Backend File
Locate the Flask backend file named app.py.

Open it using Visual Studio Code or another suitable Python code editor.

Scroll to the bottom of the file.

Locate the existing Flask server startup configuration.

The default local configuration may look like this:

app.run(
    host="127.0.0.1",
    port=5000,
    debug=True
)
C. Configure the Network Version
To rebuild the network-enabled version, modify the existing server startup configuration to use:

# ==========================================================
# START SERVER
# ==========================================================
if name == "main":
check_database()


print()
print("NAVENIE AMS PARENT RESULT PORTAL")
print("Local Access: http://127.0.0.1:5000")
print("Network Access: http://HOST-COMPUTER-IP:5000")
print()

app.run(
    host="0.0.0.0",
    port=5000,
    debug=False,
    threaded=True
)</span></code></pre><p><span>Save the modified </span><code><span>app.py</span></code><span> file.</span></p><p><strong><span>Important:</span></strong></p><ul><li><p><span>Modify the existing server startup block rather than adding a second </span><code><span>if __name__ == "__main__":</span></code><span> block.</span></p></li><li><p><span>Ensure that </span><code><span>check_database()</span></code><span> is actually defined in the application before including that function call. If it is not defined, do not include the call.</span></p></li><li><p><span>The </span><code><span>0.0.0.0</span></code><span> address is for server listening, not browser access.</span></p></li><li><p><span>Use </span><code><span>debug=False</span></code><span> for the network build.</span></p></li></ul><h4><span>D. Test the Modified Source Code</span></h4><p><span>Before rebuilding the executable:</span></p><ol start="1"><li><p><span>Open the source-code folder in Visual Studio Code.</span></p></li><li><p><span>Open the integrated terminal.</span></p></li><li><p><span>Run:</span></p></li></ol><pre><code><span>python app.py</span></code></pre><ol start="4"><li><p><span>Wait for the Flask server to start.</span></p></li><li><p><span>Open a browser on the hosting computer.</span></p></li><li><p><span>Visit:</span></p></li></ol><pre><code><span>http://127.0.0.1:5000</span></code></pre><ol start="7"><li><p><span>Confirm that the Parent Result Portal loads correctly.</span></p></li></ol><h4><span>E. Install or Upgrade PyInstaller</span></h4><p><span>Run the following command in the terminal:</span></p><pre><code><span>python -m pip install --upgrade pyinstaller</span></code></pre><p><span>Ensure that all required Python packages are installed in the same Python environment used for building.</span></p><h4><span>F. Build the Default Feedback Executable</span></h4><p><span>Configure the Flask application to use:</span></p><pre><code><span>app.run(
host="127.0.0.1",
port=5000,
debug=False

    
  

)

From the directory containing app.py, run:

pyinstaller --noconfirm --clean --onefile --noconsole --name "NAVENIE AMS" --add-data "templates;templates" --add-data "static;static" app.py
The resulting executable will be:

NAVENIE AMS.exe
G. Build the Network Version
Configure the Flask application to use:

app.run(
host="0.0.0.0",
port=5000,
debug=False,
threaded=True
)
Run:

pyinstaller --noconfirm --clean --onefile --noconsole --name "NAVENIE AMS Open Server" --add-data "templates;templates" --add-data "static;static" app.py
The resulting executable will be:

NAVENIE AMS Open Server.exe
Additional Build Requirements:

The templates and static folders must be included in the build. If the application uses other resources, such as images, logos, JSON configuration files or database files, include them as required.

The example PyInstaller commands assume that templates and static are directly inside the directory containing app.py. Adjust the paths to match the actual project structure.

If using auto-py-to-exe, configure the same executable name, one-file or one-directory option, additional files and destination folders.

Note: The two executables require separate builds because their Flask host configurations are different. The existing release already includes both versions, so rebuilding is only necessary when modifying or updating the source code.

05 | 💾 Database
NAVENIE AMS uses a local SQLite database.

The desktop application's database is located at:

%APPDATA%\NAVENIE AMS\school.db
On Windows, %APPDATA% normally points to the current user's Roaming AppData directory.

Example database location:

C:\Users\USERNAME\AppData\Roaming\NAVENIE AMS\school.db
Replace USERNAME with the Windows account name.

The database stores the desktop application's records.

Important: Keep the database file protected and create regular backups to prevent accidental data loss.

The Parent Result Checking Portal should be treated as a separate application. Do not assume that the desktop database and portal database automatically synchronise unless the relevant integration has been configured.

06 | ⚠️ Important Notes
NAVENIE AMS is designed as an offline standalone school management application.

The desktop application uses a local SQLite database.

The Parent Result Checking Portal requires its Flask backend service to be running.

Internet access is not required for local operation of the desktop application.

Two Parent Result Portal executables are included in the release.

NAVENIE AMS.exe is intended for local feedback, development, demonstration and testing.

NAVENIE AMS Open Server.exe is configured for network access.

The Parent Result Portal can be accessed over a local network when the required network settings are in place.

External access requires suitable public network connectivity and router configuration.

The desktop application and Parent Result Portal should not be assumed to synchronise their databases automatically.

Protect student information, administrator credentials and application configuration files.

Change default administrator credentials before using the system in a live environment.

Cloud database integration, including Supabase and PostgreSQL, is planned for future releases.

At St. Paul's Schools, external access was intended to improve the distribution of examination results by allowing parents and guardians to view and download their children's results remotely through a web browser. This approach can reduce unnecessary visits to the administrator's office and improve access to academic information.

07 | 🚀 Future Updates
Potential future improvements include:

Cloud Synchronization

Supabase Integration

PostgreSQL Support

Mobile Application

Teacher Portal

Student Portal

Online School Fee Payments

SMS and Email Notifications

REST API

Multi-School Management

08 | 👨‍💻 Developer
ANGEL NAITBJ
(Norbert April Igwe Theo Bar-Jehoshua Angel)

Founder, Software Engineer & System Architect

NAVENIE Technologies

09 | 📥 Download and Latest Releases
Visit the official NAVENIE AMS repository:

https://github.com/angelnaitbj/Navenie-AMS-PRJ

To obtain the latest version of NAVENIE AMS:

Open the GitHub repository.

Locate and click Releases.

Open the latest published release.

Scroll to the Assets section.

Download the available installation package and application files.

Extract the downloaded files if necessary.

Follow the installation instructions provided in this README.

The release includes the following Parent Result Portal executables:

NAVENIE AMS.exe – Local feedback and testing version.

NAVENIE AMS Open Server.exe – Network-enabled version configured for 0.0.0.0:5000.

Latest Software Version: Always visit the repository's Releases section and download the latest published software from the release's Assets area rather than relying on an older downloaded copy of the project.

10 | 🙏 Acknowledgement
Thank you for using NAVENIE AMS.

Your feedback, suggestions and contributions are appreciated as the system continues to develop and improve.

NAVENIE AMS – Simplifying Academic Administration Through Technology.

# 🎓 NAVENIE AMS v1.0 – Initial Stable Release
NAVENIE AMS (Academic Management System) is an offline, standalone school management solution developed to simplify academic administration and improve operational efficiency in educational institutions.

The system provides tools for managing student information, academic records, examination results, staff records, payment records, and other essential school administrative activities.

NAVENIE AMS consists of two applications:

NAVENIE AMS Desktop Application: A standalone Windows application for school administration.
NAVENIE AMS Parent Result Checking Portal: A Flask-based web application that allows parents and guardians to access students' examination results through a web browser.
Official GitHub Repository:
https://github.com/angelnaitbj/Navenie-AMS-PRJ

Latest Software Version: Visit the repository's [Releases](https://github.com/angelnaitbj/Navenie-AMS-PRJ/releases) section, open the latest published release, and download the available software from its Assets section.
