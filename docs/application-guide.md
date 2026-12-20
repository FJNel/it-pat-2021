# School Portal System

[Download the Windows program](https://github.com/FJNel/it-pat-2021/releases/download/v1.0.0/School-Portal-System-Windows.zip) · [Test accounts](../README.md#test-accounts) · [Project documentation](documentation.md)

Extract the ZIP and open `frmLogin_p.exe` in the extracted folder. Keep the database, pictures and folders together. Use fictional details. The program saves passwords in plain text in the database and the logs.

- [Logging in](#logging-in)
- [Creating an account](#creating-an-account)
- [Password strength](#password-strength)
- [Choosing a verification method](#choosing-a-verification-method)
- [One Time Pin](#one-time-pin)
- [Text Captcha](#text-captcha)
- [Subject average](#subject-average)
- [Class average](#class-average)
- [Viewing the logs](#viewing-the-logs)

## Logging in

1. Enter your username and password. For example, try `MolL2006ain` and `Bain!Test42` to open the learner's calculator.
2. Click the eye next to the password to show or hide what you've typed.
3. Click **Log In**. If the details don't match an account, check the spelling and try again. If they match, [choose how to verify yourself](#choosing-a-verification-method).

If you don't have an account, click **Register here**. You can click **Help** on the registration form for instructions.

![Username and password on the login form](media/image6.png)

[Login help in the program](../Help/HelpLogin.txt)

## Creating an account

1. Enter your first name and surname. Use 3 to 20 characters for each, without spaces.
2. Select your date of birth on the calendar. You can't select a future date as your birthday.
3. Choose **Learner** for the subject calculator or **Teacher** for the class calculator.
4. Choose a username of up to 30 characters without spaces. If somebody has already used it, choose another one. In the original design the computer generated the username. I added a username field to the final form.
5. Enter a password. Click the eye to check what you've typed. The label below the password must show **Medium** or **High**.
6. Click **Register new account**. The program checks your details and displays your username and password in the welcome message. Click **OK** and use those details to log in.

[Registration help in the program](../Help/HelpCreate.txt)

## Password strength

Click **Password Strength Info** on the registration form. The label changes as you type. These are the minimum requirements for each strength.

| Requirement | Medium (orange) | High (green) |
| --- | ---: | ---: |
| Lowercase letters | 2 | 2 |
| Capital letters | 2 | 2 |
| Numbers | 1 | 2 |
| Special characters | 1 | 3 |
| Total characters | 7 | 11 |

A password that falls short of **Medium** shows **Low** in red. You can't register with it. Spaces aren't allowed. The original help gives a limit of 29 characters, but the [registration form](../frmLogin_u.pas#L332-L336) accepts up to 30.

[Password help in the program](../Help/HelpPassword.txt)

## Choosing a verification method

Click the button below one of the two pictures. **One Time Pin** gives you six letters to convert into digits. **Text Captcha** gives you letters to read through a set of lines. Both challenges run on your computer.

Click **Go Back** on either screen to choose the other option. Once you've answered correctly, the program opens the screen for your account type.

[Verification options in the program](../Help/HelpOption.txt)

## One Time Pin

The program shows six capital letters. Find each letter on the keypad on the left and type its number on your keyboard. For example, A, B and C all give you 2. You don't need a phone.

| Letters | ABC | DEF | GHI | JKL | MNO | PQRS | TUV | WXYZ |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Digit | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |

| Phrase | Decoded PIN |
| --- | --- |
| LBRQIY | 527749 |
| XBODWN | 926396 |
| RLNWJM | 756956 |

The program checks your answer as soon as you type the sixth digit. If you get an error, check each letter again. Click **Reset** for a new phrase.

![Keypad and a six-letter phrase](media/image8.png)

[One Time Pin help in the program](../Help/HelpOTP.txt)

## Text Captcha

Look in the bottom left corner for the number of letters and whether they're capitals or lowercase. Type the letters in the box below the picture, using the case shown. The program checks your answer when you've typed the required number of letters.

I varied the angle, size and spacing of the letters and drew lines in similar shades of green to make them harder to recognise. If two letters are too close together to read, click **Reset** for another picture.

![Letters and lines on the Text Captcha screen](media/image9.png)

[Captcha help in the program](../Help/HelpCaptcha.txt)

## Subject average

A speech out of 10 might count 30% of your mark, while a test out of 100 counts 70%. Enter the weight of each task separately.

| Task name | Your mark | Task total | Task weight | Percentage |
| --- | ---: | ---: | ---: | ---: |
| Speech | 8 | 10 | 30 | 80% |
| Test | 70 | 100 | 70 | 70% |

1. Enter up to four tasks. The name is optional. **Task Total** is the number of marks available. Your mark can't exceed the total.
2. Leave the mark, total and weight at zero for unused rows. The program skips tasks with a total of zero. The weights must add up to 100.
3. Click **Calculate Average** and enter the subject name when prompted.

The program shows the percentage for each task and rounds the subject average to a whole number, as it would appear on a report card. In this example the speech contributes 24 marks and the test contributes 49, giving you **73%**.

![Molly's three IT tasks give her an average of 77%](media/image10.png)

Click **Reset** to clear all four rows. **Close** closes the log file and exits the program.

[Learner help in the program](../Help/HelpLearners.txt)

## Class average

1. Click **Add learners**. The first time, enter the class name, for example `10-5`. The program adds the headings above the list.
2. Enter the number of learners you want to add. You need at least one.
3. Enter each learner's first name, surname and percentage. Both names are required. Type `75` for 75%. A blank percentage counts as zero.
4. Check the name and percentage in the confirmation message. Click **OK** to continue. Each learner appears in the list and their percentage is added to the running total.
5. Click **Add learners** again to extend the list without repeating the headings. Click **Calculate Class average** to divide the total by the number of learners.

You can't edit a result once you've added it. Click **Reset** to start again. If every mark is zero, the program reports that there are no percentages to work with. **Close** closes the log file and exits the program.

![The six learners in IT Gr10 averaged 64,83%](media/image11.png)

[Teacher help in the program](../Help/HelpTeachers.txt)

## Viewing the logs

Log in as `PortalAdmin` with `Log!Test42`. Enter `Y` to skip verification or `N` to try one of the two challenges.

Select 15 October 2021, enter `15h31` and click **Load** to see the [sample log](../Logs/2021_10_15%20at%2015h31.txt). Use the date and time the file was created. You can't load the log you're writing to now.

![Administrator viewing the registration and login events](media/image12.png)

Use **Go to Learner panel** or **Go to Teacher panel** to try either calculator.

[Read both sample logs](sample-logs.md)
