# Windows scanner

The repository includes an API-based scanner at [dist/scanner.exe](../dist/scanner.exe). The [signed deployment copy](../../Daikai/scanner.exe) and [Task Scheduler definition](../../Daikai/DaikaiCrackDetectorMonthlyScan.xml) are in the Daikai folder. The task is configured to run `C:\Daikai\scanner.exe` as SYSTEM at 10:00 a.m. on the first day of every month.

The bundled scanner identifies itself as version 0.3.6. It collects Windows inventory and indicators, writes report and alert JSON files, and submits the report through the API.

## Build the checked-in source

[scanner.py](../scanner.py) collects installed software and running processes and writes the report to MySQL through SSH. Reproducing the API-based executable requires the source for version 0.3.6.

Run these commands from `Crack_detector/` with 64-bit Python 3.13 installed on Windows.

```powershell
py -3.13 -m pip install pyinstaller psutil mysql-connector-python "sshtunnel==0.4.0" "paramiko==2.11.0"
py -3.13 -m PyInstaller --distpath .\dist-source --workpath .\build-source .\scanner.spec
```

The build writes `dist-source\scanner.exe`. The [spec](../scanner.spec) packages it as a single executable with no console window. The [Daikai signing script](../../Daikai/sign_scanner.bat) uses SignTool and the Daikai PFX to sign the deployed copy.
