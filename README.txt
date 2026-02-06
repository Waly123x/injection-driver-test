============================================================
  WINDOWS DRIVER INJECTOR v1.0
  Educational Purposes Only - VM Testing
============================================================

CONTENTS:
  DriverInjector.exe  - The driver injection tool
  test_driver.sys     - Minimal test kernel driver
  README.txt          - This file

============================================================
  HOW TO USE
============================================================

1. Place both files (DriverInjector.exe + test_driver.sys) 
   in the SAME folder.

2. Right-click DriverInjector.exe -> "Run as administrator"
   (Or it will auto-prompt for admin via UAC)

3. The GUI loading screen will appear and run compatibility
   checks on your system:
   - Administrator privileges
   - Windows 10/11 x64
   - Driver loading capability
   - HVCI status
   - Vulnerable driver availability

4. If compatible, the tool transitions to CMD mode and
   begins the injection process automatically.

5. The tool tries 3 injection methods in order:
   
   Method 1: Direct NtLoadDriver
   - Uses SeLoadDriverPrivilege + registry manipulation
   - Fastest method, may fail due to DSE
   
   Method 2: Vulnerable Driver DSE Bypass
   - Uses a signed vulnerable driver to disable DSE
   - Requires RTCore64.sys or gdrv.sys in same folder
     or in C:\Windows\System32\drivers\
   
   Method 3: Service Control Manager (SCM)
   - Standard Windows service creation
   - Fallback method

6. After injection, the result is displayed:
   - SUCCESS: Driver is loaded in kernel memory
   - FAILED:  Error details are shown

7. If successful, a cleanup is scheduled via RunOnce
   registry key. The driver will be AUTOMATICALLY REMOVED
   after the next system restart.

============================================================
  IMPORTANT NOTES
============================================================

- MUST run as Administrator
- x64 (64-bit) Windows 10 or 11 ONLY
- The test driver does nothing harmful - it simply loads
  and unloads. Check kernel debugger output for messages.
- Driver is REMOVED after restart (RunOnce cleanup)
- A log file (driver_injector.log) is created in the
  working directory for troubleshooting
- No test signing mode required

============================================================
  TROUBLESHOOTING
============================================================

"Driver signature verification failed" / NTSTATUS 0xC0000428:
  -> DSE (Driver Signature Enforcement) blocked the load
  -> Place a vulnerable driver (RTCore64.sys) in the same
     folder and re-run. The tool will use it to bypass DSE.

"Access denied" / "Insufficient privileges":
  -> Make sure you're running as Administrator
  -> Right-click -> Run as administrator

"Driver file not found":
  -> Make sure test_driver.sys is in the SAME folder
     as DriverInjector.exe

"Service already exists":
  -> A previous run may have left traces
  -> Open cmd as admin and run:
     sc delete InjectedTestDriver
  -> Then try again

============================================================
  FOR EDUCATIONAL AND VM TESTING PURPOSES ONLY
============================================================
