# Destroyer

Destroyer is a secure data-erasure prototype for IT asset recycling. It combines an interactive CLI and a REST API with an asynchronous wipe engine and auditable reports.

## What it does

- Separates device selection, wipe execution, and report generation.
- Supports Windows and Linux workflows with multiple erasure methods.
- Generates PDF certificates with QR codes and SHA-256 log hashes to support later verification.

**Stack:** Python, Flask, ReportLab.

## Explore the project

- [Source code](Destroyer/)
- [Project report](Destroyer_Research_report.pdf%20%281%29.pdf)
- [License](LICENSE)

**Safety:** Erasure is irreversible. Review the code and use only a disposable test device in an isolated environment. Do not expose a demo instance publicly or reuse demo credentials.

<details>
<summary>Demo screenshots</summary>

<img width="395" height="560" alt="Destroyer demo screenshot 1" src="https://github.com/user-attachments/assets/fceaa130-bf1e-4cee-ab39-3902446c8a7f" />
<img width="1439" height="851" alt="Destroyer demo screenshot 2" src="https://github.com/user-attachments/assets/527629bc-3862-4dad-a829-6b89d3191095" />
<img width="1439" height="851" alt="Destroyer demo screenshot 3" src="https://github.com/user-attachments/assets/39373f71-d3fe-4813-8047-93d88b4893d7" />
<img width="1439" height="847" alt="Destroyer demo screenshot 4" src="https://github.com/user-attachments/assets/6a7c5d67-4f53-4819-860f-783aca0296dd" />
<img width="1439" height="849" alt="Destroyer demo screenshot 5" src="https://github.com/user-attachments/assets/1ead0d3f-6f7e-402b-951f-390919d0c6f6" />
<img width="1439" height="852" alt="Destroyer demo screenshot 6" src="https://github.com/user-attachments/assets/e1e54983-0e2a-46b0-ad0a-6b97353780f0" />
<img width="1439" height="850" alt="Destroyer demo screenshot 7" src="https://github.com/user-attachments/assets/6c5220e2-24fe-49a8-8365-20283d5c2611" />

</details>
