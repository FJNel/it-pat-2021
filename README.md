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

[Project documentation (Markdown version of the Word and PDF report)](docs/documentation.md) · [Word document](IT%20PAT%202021%20Documentation.docx) · [PDF](IT%20PAT%202021%20Documentation.pdf)

---

## Running the Program

1. Open [frmLogin_p.dproj](frmLogin_p.dproj) in Delphi 2010 on Windows. Keep `imgHide.jpg` and `imgShow.jpg` in the working directory for the password controls.
2. Open the `dmUserLogin_u` data module and select `conUserDatabase`. The connection now uses a relative path. In **ConnectionString**, browse to `UserLoginE.mdb` in the project folder and select **Test Connection**.
3. Set **Active** to `True` on `tblData`, then build and run the project.
4. Register a new learner or teacher account. Choose a unique username of up to 30 characters without spaces and enter it on the registration form. Use the same username to log in.
5. After logging in, choose **One Time Pin** or **Text Captcha**. For the PIN, look up each of the six letters on the keypad picture and type the corresponding six digits in the text box. For the CAPTCHA, type the letters in the image.

The database and log folder start empty. Both verification options run on the same computer. Use test details and a password you don't use elsewhere.

---

## Calculating Averages

### Learner

Enter the mark you received, the total mark and the weight of each task. You can enter up to four tasks. Their weights must add up to 100%.

![Molly Bain’s theory, practical and informal tests count 50%, 40% and 10% towards her IT mark of 77%](docs/media/image10.png)

### Teacher

Select **Add learners** to enter the class results, then **Calculate Class average**. The program lists each learner's percentage above the class average.

![Beatrice Rahman’s six learners scored 59%, 55%, 87%, 43%, 67% and 78%, giving a class average of 64,83%](docs/media/image11.png)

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
