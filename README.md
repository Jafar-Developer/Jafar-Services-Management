# Jafar-Services-Management
A lightweight MVP tool to efficiently manage, inspect, and repair Windows services.

<div align="center">

<a href="https://github.com/Jafar-Developer/Jafar-Services-Management/releases/tag/1.0.0.0">
  <img src="https://img.shields.io/badge/Download_Now-v1.0.0.0_MSI-2EA44F?style=for-the-badge&logo=windows&logoColor=white" alt="Download Latest Release" height="48">
</a>

</div>

**Jafar Services Management (JSM)** is a Windows utility built with C#, .NET 10 (ReadyToRun), CsWin32/Win32 API, and WinForms, designed for practical Windows service management and maintenance.

### Key Features (v1.0.0.0 MVP)
- **Service Management & Safety:** Manage services with a right-click context menu, a details view, protection against modifying critical system services, and exporting service names to a file.
- **Separate Properties Window:** Inspect service properties and states in a dedicated window.
- **Orphan Services Manager:** Detect services pointing to missing binaries/DLLs with repair and delete options.
- **Auto & Delayed Auto Services Manager:** Scan automatic and delayed-start services asynchronously with progress feedback.

### About the Developer
I am Jafar, 14 years old, focused on Windows internals, system maintenance, and troubleshooting with C#. This MVP release follows 154 days of continuous work, research, and hands-on testing.

## 🔒 Security & Verification 

| Component | VirusTotal Scan | SHA-256 Checksum |
| :--- | :---: | :--- |
| **Installer**<br>`JafarServicesManagement_Setup.msi` | <a href="https://www.virustotal.com/gui/file/eb797bb26c77d73a3e021b92a6e387ab671b189a4ec3c4dfec59a0cf69c9f365"><img src="https://img.shields.io/badge/VirusTotal-Scan_Result-394EFF?style=flat-square&logo=virustotal" width="145" alt="VirusTotal"></a> | `eb797bb26c77d73a3e021b92a6e387ab671b189a4ec3c4dfec59a0cf69c9f365` |
| **Core Application**<br>`jservmgmt.exe` | <a href="https://www.virustotal.com/gui/file/a6282f98a701cd5f93dface681c9289eaac3f8ecbeeeea0619978d8a928a87ec"><img src="https://img.shields.io/badge/VirusTotal-Scan_Result-394EFF?style=flat-square&logo=virustotal" width="145" alt="VirusTotal"></a> | `a6282f98a701cd5f93dface681c9289eaac3f8ecbeeeea0619978d8a928a87ec` |
| **Core Library**<br>`jservmgmt.dll` | <a href="https://www.virustotal.com/gui/file/6eb21aaca73b38a8a17fceef5247265359977d51e32032b9962a75616ed06602"><img src="https://img.shields.io/badge/VirusTotal-Scan_Result-394EFF?style=flat-square&logo=virustotal" width="145" alt="VirusTotal"></a> | `6eb21aaca73b38a8a17fceef5247265359977d51e32032b9962a75616ed06602` |
| **Updater**<br>`jsmupdater.exe` | <a href="https://www.virustotal.com/gui/file/25520a4033ec9f0ab29aed047b9b79f10d96ad286c571f05df0d1baee2e3351b"><img src="https://img.shields.io/badge/VirusTotal-Scan_Result-394EFF?style=flat-square&logo=virustotal" width="145" alt="VirusTotal"></a> | `25520a4033ec9f0ab29aed047b9b79f10d96ad286c571f05df0d1baee2e3351b` |
