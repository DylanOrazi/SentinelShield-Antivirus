SENTINELSHIELD ANTIVIRUS
Version 1.0.0
Developed by Dylan Orazi
Cybersecurity / Software Engineering

============================================================
PROJECT OVERVIEW
============================================================

SentinelShield Antivirus is a Windows-based cybersecurity application developed using C#, .NET 10, Windows Forms, SQLite, and Windows Services.

The application demonstrates antivirus architecture through signature-based threat detection, heuristic risk analysis, executable inspection, script analysis, quarantine management, background file monitoring, and security reporting.

SentinelShield was developed across 40 structured development phases as an advanced personal technology portfolio project, combining cybersecurity, software engineering, database management, and Windows system administration.

============================================================
KEY FEATURES
============================================================

SECURITY DASHBOARD

- Overall protection status
- Total files scanned
- Total threats detected
- Last scan timestamp
- Background service status
- Service heartbeat monitoring
- Background scan statistics
- Recent background security alerts

FILE SCANNING

- Quick Scan of the default Downloads folder
- Full Scan of a selected directory
- Custom Scan of an individual file
- SHA-256 hash generation
- File extension inspection
- Portable Executable (PE) analysis
- Script content analysis
- File and folder exclusions
- Successful, excluded, and failed scan statistics
- Scan exception handling

THREAT DETECTION

- Signature-based threat detection
- Local SQLite threat signature database
- SHA-256 signature matching
- Heuristic risk scoring
- Threat severity classification
- Deceptive double-extension detection
- Configurable executable analysis
- Configurable script analysis
- Detailed scan results

QUARANTINE MANAGEMENT

- Quarantine detected threats with user confirmation
- View quarantined files
- Record original file locations
- Restore quarantined files
- Permanently delete quarantined files
- Maintain historical threat detection records

BACKGROUND PROTECTION

- Independent Windows Service
- Real-time monitoring of the designated Watch directory
- Automatic scanning of newly created and modified files
- FileSystemWatcher integration
- Debounced background scanning
- Pause and resume monitoring
- Named pipe communication
- Service heartbeat monitoring
- Automatic watcher recovery attempts
- Service lifecycle synchronization
- Persistent background scan statistics
- Background operation without the desktop application open

SECURITY HISTORY AND REPORTING

- Threat detection history
- Background scan history
- File activity logging
- Threat alert logging
- Heuristic warning logging
- Persistent security statistics
- Historical SHA-256 scan records

APPLICATION SETTINGS

- Enable or disable PE executable analysis
- Enable or disable script content analysis
- Manage individual file exclusions
- Manage folder exclusions

============================================================
TECHNOLOGIES USED
============================================================

- C#
- .NET 10
- Windows Forms
- SQLite
- Windows Services
- FileSystemWatcher
- Named Pipes
- SHA-256 Cryptographic Hashing
- JSON
- LINQ
- PowerShell
- Visual Studio
- Object-Oriented Programming

============================================================
APPLICATION ARCHITECTURE
============================================================

SentinelShield uses a modular architecture that separates graphical interface functionality, file scanning, database operations, quarantine management, and background monitoring.

SentinelShield.UI

- Windows Forms graphical interface
- Security dashboard
- Manual scanning controls
- Quarantine management
- Threat history
- Exclusion management
- Application settings

SentinelShield.Engine

- File scanning engine
- SHA-256 hash generation
- File type inspection
- PE executable analysis
- Script content analysis
- Heuristic risk scoring
- Threat classification

SentinelShield.Database

- SQLite database management
- Threat signature storage
- Signature lookup
- Threat history persistence

SentinelShield.Quarantine

- Quarantine file management
- Original file location tracking
- File restoration
- Permanent file deletion

SentinelShield.Service

- Independent background protection
- File activity monitoring
- Automatic background scanning
- Heartbeat generation
- Monitoring control communication
- Background scan statistics
- Security and activity logging
- Watcher lifecycle management

============================================================
DETECTION ENGINE
============================================================

SentinelShield combines multiple file inspection techniques to evaluate potentially suspicious files.

1. Signature-Based Detection

Generates a SHA-256 hash of the selected file and compares it against signatures stored in the local threat database.

2. File Extension Inspection

Examines file extensions associated with executable or script-based content.

3. Double-Extension Detection

Identifies potentially deceptive filenames that combine document, image, media, or archive extensions with executable or script extensions.

4. PE Executable Analysis

Inspects Windows Portable Executable files and evaluates their executable header information.

5. Script Content Analysis

Examines supported script files for potentially suspicious content and behavioral indicators.

6. Heuristic Risk Scoring

Combines detected indicators into a numerical risk score.

7. Threat Classification

Assigns an appropriate classification based on signature matches and heuristic analysis.

Heuristic classifications include:

- Clean
- Low
- Moderate
- High

A heuristic warning does not necessarily indicate that a file contains malware.

============================================================
FALSE-POSITIVE CALIBRATION
============================================================

During security testing, SentinelShield's original double-extension detection rule assigned unnecessary risk points to legitimate executable filenames containing multiple periods.

The detection rule was refined to distinguish ordinary application component names from potentially deceptive filenames.

BEFORE CALIBRATION

SentinelShield.UI.exe
Risk Score: 40
Classification: Moderate

SentinelShield.Service.exe
Risk Score: 40
Classification: Moderate

AFTER CALIBRATION

SentinelShield.UI.exe
Risk Score: 15
Classification: Low

SentinelShield.Service.exe
Risk Score: 15
Classification: Low

The refinement removed 25 unnecessary heuristic risk points from both legitimate executables, representing a 62.5% reduction in their original scores.

Detection of the tested deceptive double-extension filename remained functional.

Additional testing included legitimate Windows executables, third-party applications, and independently developed portfolio applications.

These results represent controlled testing and do not establish a comprehensive real-world false-positive rate.

============================================================
WINDOWS SERVICE
============================================================

Service Name:
SentinelShieldService

Display Name:
SentinelShield Service

Service Executable:
SentinelShield.Service.exe

Installed Service Location:
C:\Program Files\SentinelShield\Service

Application Data Location:
C:\ProgramData\SentinelShield

Monitored Directory:
C:\ProgramData\SentinelShield\Watch

Service Data Directory:
C:\ProgramData\SentinelShield\Service

Heartbeat Interval:
10 seconds

Named Pipe:
SentinelShieldMonitoring

The Windows Service allows SentinelShield to continue monitoring its designated directory even when the desktop application is closed.

============================================================
BACKGROUND SERVICE FILES
============================================================

service_status.txt

- Stores service heartbeat information.

file_activity.log

- Records filesystem activity and monitoring lifecycle events.

background_scans.log

- Records background file scanning results.

background_statistics.json

- Stores persistent background scan statistics.

threat_alerts.log

- Records detected threats and heuristic warnings.

============================================================
SYSTEM REQUIREMENTS
============================================================

Operating System:
Windows operating system supported by .NET 10

System Architecture:
64-bit Windows (x64)

Required Runtime:
.NET 10 Desktop Runtime (x64)

Administrator Privileges:
Required for Windows Service installation and administration.

Deployment Type:
Framework-dependent

Development Environment:
Visual Studio

Visual Studio is not required to run the published application.

============================================================
HOW TO RUN
============================================================

RUNNING THE PUBLISHED APPLICATION

1. Install the .NET 10 Desktop Runtime (x64) if it is not already installed.

2. Extract the SentinelShield release package.

3. Open the Application folder.

4. Double-click SentinelShield.UI.exe.

5. The SentinelShield security dashboard should appear.

6. Select Quick Scan, Full Scan, or Custom Scan to begin scanning files.

7. Use the navigation sidebar to access quarantine, threat history, exclusions, and application settings.

Keep all supporting DLL files and configuration files alongside their corresponding executables.

The Windows Service must be installed and running separately for background monitoring functionality.

Refer to the accompanying deployment documentation for Windows Service installation and uninstallation instructions.

RUNNING FROM SOURCE CODE

1. Download or clone the project repository.

2. Install Visual Studio with the required .NET desktop development tools.

3. Install the appropriate .NET 10 SDK.

4. Open the SentinelShield Visual Studio solution.

5. Restore the required NuGet packages.

6. Set SentinelShield.UI as the startup project.

7. Build or rebuild the solution.

8. Start the application.

============================================================
RELEASE PACKAGE STRUCTURE
============================================================

SentinelShield-v1.0.0
    Application
        SentinelShield.UI.exe
        Supporting DLL files
        Runtime configuration files
        Application dependencies

    Service
        SentinelShield.Service.exe
        Supporting DLL files
        Runtime configuration files
        Service dependencies

Both the desktop application and Windows Service are published using Release configuration for Windows x64.

============================================================
SECURITY AND FUNCTIONALITY TESTING
============================================================

The following functionality was tested during development:

- Known test signature detection
- SHA-256 hash matching
- Heuristic risk classification
- Legitimate executable scanning
- False-positive calibration
- Deceptive double-extension detection
- Individual file exclusions
- Folder exclusions
- Quarantine functionality
- Quarantine restoration
- Permanent quarantine deletion
- Threat history persistence
- Background file monitoring
- Windows Service startup
- Windows Service shutdown
- Windows Service restart
- Heartbeat reliability
- Pause and resume monitoring
- Background scan logging
- Persistent background statistics
- Single service process verification
- Duplicate scan prevention in controlled tests
- Inaccessible file handling
- Quick Scan functionality
- Full Scan functionality
- Custom Scan functionality
- Standalone application execution
- Release package verification

All controlled threat detection tests were performed using harmless test files.

============================================================
SCREENSHOTS
============================================================

Application screenshots are available in the Screenshots folder.

01_Dashboard.png
02_Custom_Scan.png
03_Quick_Scan.png
04_Full_Scan.png
05_Heuristic_Detection.png
06_Quarantine.png
07_Threat_History.png
08_Exclusions.png
09_Background_Scan_History.png
10_Settings.png
11_Background_Alerts.png
12_Windows_Service.png

============================================================
KNOWN LIMITATIONS
============================================================

- The local threat signature database is limited in scope.

- SentinelShield does not guarantee detection of all malware or emerging security threats.

- Heuristic analysis may produce false-positive or false-negative results.

- Background monitoring is limited to the designated monitored directory.

- Filesystem events missed during monitoring interruptions are not automatically recovered.

- Files created while monitoring is paused may require a subsequent scan.

- Automatic watcher recovery has been implemented, but recovery from actual internal watcher failures has not undergone fault-injection testing.

- Quick Scan and Full Scan currently provide folder scanning statistics rather than comprehensive threat remediation workflows.

- Comprehensive real-world malware detection benchmarking has not been performed.

- Standalone deployment has been verified on the development computer. Clean-machine installation testing remains outstanding.

============================================================
SKILLS DEMONSTRATED
============================================================

- Cybersecurity application development
- Antivirus architecture
- Threat detection engineering
- Heuristic risk analysis
- False-positive calibration
- Cryptographic file hashing
- Windows Forms application development
- Windows Service development
- Interprocess communication
- SQLite database management
- Filesystem monitoring
- Multithreading and synchronization
- Exception handling
- Resource management
- Persistent application data
- Security logging
- Software testing
- Regression testing
- Application deployment
- Technical documentation
- Object-oriented software engineering

============================================================
FUTURE IMPROVEMENTS
============================================================

- Expanded malware signature database
- Automated signature database updates
- Advanced heuristic analysis
- Enhanced executable inspection
- Digital signature and publisher verification
- Scheduled scanning
- Configurable background monitoring locations
- Recovery of missed filesystem events
- Enhanced threat remediation workflows
- Improved security reporting
- Additional automated unit and integration tests
- Dedicated application installer
- Expanded deployment compatibility testing

============================================================
DISCLAIMER
============================================================

SentinelShield Antivirus is an educational cybersecurity and software engineering portfolio project.

It was developed to demonstrate practical knowledge of antivirus architecture, security monitoring, threat detection, application development, and Windows system administration.

SentinelShield is not intended to replace Microsoft Defender or other professionally maintained endpoint security solutions.

Users should maintain their existing antivirus protection when running SentinelShield.

The application does not guarantee comprehensive malware detection, complete system protection, or prevention of all security threats.

============================================================
AUTHOR
============================================================

Dylan Orazi

SentinelShield Antivirus

Category:
Cybersecurity / Programming / Software Engineering

Development Approach:
40 Structured Development Phases

Version:
1.0.0

Release:
Initial Portfolio Release

============================================================
END OF README
============================================================