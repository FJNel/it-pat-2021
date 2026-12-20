# School Portal System

**Developer:** Johan Nel<br>
**Grade:** 10<br>
**School:** Hoërskool Secunda<br>
**Year:** 2021<br>
**Project Type:** IT PAT (Practical Assessment Task)<br>
**Language:** Delphi 2010<br>
**Database:** Microsoft Access (`UserLoginE.mdb`)

---

## Overview

I wrote the School Portal System for my Grade 10 IT PAT. A learner can calculate a weighted average for a subject and a teacher can calculate the average for a class. I also added an administrator account so that I could view the log files and test both screens.

[Application guide](docs/application-guide.md) · [Sample logs](docs/sample-logs.md) · [Project report](docs/documentation.md) · [All documentation](docs/README.md)

[Word document](IT%20PAT%202021%20Documentation.docx) · [PDF](IT%20PAT%202021%20Documentation.pdf)

---

## Running the Program

[Download School Portal System for Windows (ZIP)](https://github.com/FJNel/it-pat-2021/releases/download/v1.0.0/School-Portal-System-Windows.zip)

1. Extract the whole ZIP to a folder you can write to. You don't need Delphi.
2. Open `frmLogin_p.exe` from that folder. Keep `UserLoginE.mdb` and the other files alongside it.
3. Log in with one of the accounts below. You can also register a learner or teacher with a unique username of up to 30 characters without spaces.
4. Choose **One Time Pin** or **Text Captcha**. For the PIN, look up each of the six letters on the keypad picture and type the corresponding six digits. For the CAPTCHA, type the letters in the image. As the administrator, you can enter `Y` when asked to skip this step.

### Test accounts

| Role | Username | Password |
| --- | --- | --- |
| Learner | `MolL2006ain` | `Bain!Test42` |
| Teacher | `BeaT1985man` | `Class!Test7` |
| Administrator | `PortalAdmin` | `Log!Test42` |
| Other learners | `TroyDemo`, `IrmaDemo`, `AdamDemo` | `Learner!21` |

To open the [sample log](Logs/2021_10_15%20at%2015h31.txt) as the administrator, select 15 October 2021, enter `15h31` and click **Load**.

Use fictional details if you register. The program saves passwords in plain text in both the database and the log files.

---

## Calculating Averages

### Learner

Enter the mark you received, the total mark and the weight of each task. You can enter up to four tasks. Their weights must add up to 100%.

![Molly Bain’s theory, practical and informal tests count 50%, 40% and 10% towards her IT mark of 77%](docs/media/image10.png)

### Teacher

Select **Add learners** to enter the class results, then **Calculate Class average**. The program lists each learner's percentage above the class average.

![Beatrice Rahman’s six learners scored 59%, 55%, 87%, 43%, 67% and 78%, giving a class average of 64,83%](docs/media/image11.png)

---

## Building from Source

1. Open [frmLogin_p.dproj](frmLogin_p.dproj) in Delphi 2010 on Windows. Keep `imgHide.jpg` and `imgShow.jpg` in the working directory for the password controls.
2. Open the `dmUserLogin_u` data module and select `conUserDatabase`. The connection uses `UserLoginE.mdb` in the project folder. Keep the path relative if you move the project.
3. Set **Active** to `True` on `tblData`, then build and run the project.

---

## Project Files

- [frmLogin_u.pas](frmLogin_u.pas) handles registration and login.
- [frmVerify_u.pas](frmVerify_u.pas) generates the keypad and CAPTCHA challenges.
- [frmEnd_u.pas](frmEnd_u.pas) contains the two calculators and the administrator's log viewer.
- [Help](Help/) contains the instructions for each screen. The program writes activity logs to [Logs](Logs/).

---

## Resources & References

- Mr Long's tutorials on [setting up the database](https://www.youtube.com/watch?v=RIv0XFQJaM8&list=PLxAS51iVMjv8Xl1FfV9GQ2dwhqttUrAT6&index=10) and [logging](https://www.youtube.com/watch?v=bUpSl3fvPNs)
- Embarcadero, [Common Properties and Methods of Canvas](https://docwiki.embarcadero.com/RADStudio/Sydney/en/Common_Properties_and_Methods_of_Canvas) (used to draw the CAPTCHA)
