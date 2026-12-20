# School Portal System

Cybersecurity – Code generation, Grade 10, Johan Nel, Hoërskool Secunda

This is the Markdown edition of the same 2021 report submitted in Word and PDF. I’ve kept the original planning diagrams and screenshots. The registration form changed after I drew them. The screenshots show the test accounts I used at the time. You can log in with the [test accounts](../README.md#test-accounts) and try each screen.

[User guide](application-guide.md) · [Word document](../IT%20PAT%202021%20Documentation.docx) · [PDF](../IT%20PAT%202021%20Documentation.pdf)

- [Define the task](#define-the-task)
- [User requirements](#user-requirements)
- [Description of flow diagram](#description-of-flow-diagram)
- [GUI design](#gui-design)
- [Data dictionary](#data-dictionary)
- [Extra information](#extra-information)
  - [Premade users](#premade-users-in-the-database)
  - [Captcha generator links](#captcha-generator-links)
  - [Connecting the database in Delphi](#enable-the-database-in-the-delphi-program)

**Please note:** I did most of the work up to Form 2 before the PAT was explained, so some of it might be extra. We used an example of a program for the school in class on 30 September. I had already come up with the idea when I started the PAT on 22 September.

## Define the task

### In short

I will be designing and coding a program for the school. My original plan was to generate a username. In the version in this repository, each user chooses one when registering. It will allow Learners, Teachers, and Admins to log in. When the username and password are correct, they complete a challenge using the computer-generated captcha or one-time PIN.

For the one-time PIN (OTP), you get a phrase on the screen. Use the keypad picture as a reference and type the six matching digits into the text box. There’s no SMS.

For the captcha, the program draws lines across a few random characters. Retype the characters to continue.

The admin can skip this step. Both challenges run on the same computer and neither provides an independent second factor.

After the user enters the captcha/OTP correctly, they can use the program that is specifically made for them:

- The learner will be able to calculate their average for a subject using weights.

- The teacher will be able to calculate a class average after entering the marks for several learners.

- The admin will be able to load log files into a rich edit.

### Topic

The topic for this PAT is code generation. I planned to generate usernames, captchas and one-time PINs in Delphi. I kept the two challenges and changed registration to accept a username chosen by the user. The program should also be able to determine the strength of the password. When the user logs in, the program should allow the user to enter the automatically generated captcha code to verify that they are human, and after that they should be taken to the last form (Form 3) where they can use the program that is designed for their user type.

### Purpose/Needs

My program will be used to register users, test password strength, and allow users to log into their account. It could be used by a school as a login portal for learners and teachers. Admins will also be able to use it to test the system and make sure everything works as expected.

### Possible Solution

My original design included an algorithm to create usernames. The program will use if-statements to test the strength of the password, and it will use for-loops to generate captcha codes and one-time PINs.

I’ll use three forms.

- One to create a new user profile/account or log in to an existing user profile/account.

- One to check if the user is a human. This form will contain the captcha code and OTP.

- The last form will be a program that is specifically designed for the user.

### Scope

My program will be able to use a database to store and save the username and password. Users will not be able to edit their profiles once an account is created. Passwords and all information about the user will not be encrypted (meaning that anyone who can open the database can see this information). The program will not be able to send information to external devices such as phones to verify the identity of the user. I found it difficult to use APIs in Delphi 2010. It is easier when using a newer version of Delphi, or another programming language.

## User requirements

### What will the system do?

This system will allow users to create an account if they have not done so before. The user must enter an unused username without spaces, up to 30 characters long. When their account has been created, and the database has recorded it, the user will be able to log in.

When the user logs in and their information is correct, they will be required to verify their identity by using an OTP, or to verify that they are human by using the built-in captcha system.

After successful login and verification, the user will be able to use the program designed for their user type.

### How will the system be used?

The system will use a database system to register and verify users. The computer will then generate codes (OTP and Captcha codes), to verify the user. After successful login and verification, the user will be able to use the program designed for their user type.

### Who will use the system?

The system will be used by the learners, teachers, and network administrators of the school. Their roles are described below.

#### Learner

This user will be a learner of the school.

<table>
<thead>
<tr>
<th></th>
<th><strong>Description</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td>Role</td>
<td>This user will use this program to log in using a username and password of their choice. When logged in, they will be able to use a program to calculate their average for a subject by entering their marks and the weight of each task.</td>
</tr>
<tr>
<td>Activity</td>
<td><p>The learner will be able to:</p>
<ul>
<li><p>Create an account</p></li>
<li><p>Log in</p></li>
<li><p>Complete the verification challenge</p></li>
<li><p>Be able to calculate their average for a subject by entering their marks for tasks, and the weight of each task.</p></li>
</ul></td>
</tr>
<tr>
<td>Limitations</td>
<td>The learner will not be able to access log files. They will not be able to save the average they calculate (as this isn’t the primary focus of the PAT).</td>
</tr>
</tbody>
</table>

#### Teacher

This user will be one of the teachers at the school.

<table>
<thead>
<tr>
<th></th>
<th><strong>Description</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td>Role</td>
<td>This user will use this program to log in using a username and password of their choice. They will be able to read marks into the computer to calculate a class/grade average.</td>
</tr>
<tr>
<td>Activity</td>
<td><p>The teacher will be able to:</p>
<ul>
<li><p>Create an account (the teacher should select the teacher option)</p></li>
<li><p>Log in</p></li>
<li><p>Complete the verification challenge.</p></li>
<li><p>Read marks into the computer to calculate the class average.</p></li>
</ul></td>
</tr>
<tr>
<td>Limitations</td>
<td>The teacher’s limitations are quite like those of the learner. They won’t be able to access log files. They will not be able to save the class average or the information of learners (as this isn’t the primary focus of the PAT).</td>
</tr>
</tbody>
</table>

#### Network Administrator

The Network Administrator (or Admin) is someone that has computer knowledge. They can control the whole system and see what goes wrong using log files.

<table>
<thead>
<tr>
<th></th>
<th><strong>Description</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td>Role</td>
<td>The admin will be able to log in with their username and password. When they do so, they get access to admin features. They debug and test the program using the log files that the program will create, to make sure everything works as expected. They can also bypass verification.</td>
</tr>
<tr>
<td>Activity</td>
<td><p>The admin will be able to:</p>
<ul>
<li><p>Create an account for another user</p></li>
<li><p>Log in</p></li>
<li><p>Bypass verification</p></li>
<li><p>They can load Log files to debug the program and make sure everything works as expected.</p></li>
<li><p>They will be able to access the Learner’s panel and teacher’s panel.</p></li>
</ul></td>
</tr>
<tr>
<td>Limitations</td>
<td>Admins don’t really have any limitations. Their limitations are defined by the limitations mentioned in the scope of the project.</td>
</tr>
</tbody>
</table>

## Description of flow diagram

![Flow through registration, login and the three user panels](media/image1.png)

When the program is opened, the user will be on the Log In screen.

If the user isn’t registered, they will be taken to the Account Creation screen, so that they can register. When they have registered successfully, they will be taken back to the Log In screen where they can log in.

If the user is registered, they can log in by typing in their username and password. When the user logs in, the computer will recognise if the user is an Admin, Teacher or Learner.

If both the Username and Password are correct, the user will be taken to the verification screen where they can select if they want to be verified by OTP, or Captcha. If the user is an admin, the computer will ask them if they want to skip verification.

If the user selects OTP, the OTP will be displayed to the user. If the user enters the OTP correctly, they will be taken to the last form where they will be able to use the program designed for their user type; otherwise, the user can try again.

If the user selects Captcha, the Captcha will be displayed to the user. If the user re-enters the Captcha correctly, they will be taken to the last form where the user will be able to use the program designed for their user type; otherwise, the user can try again.

On the last form, where the user can use the program designed for their user type, the user can close the program. They can also close the program on the log in screen.

## GUI Design

**Note:** I only included input, processing and output (IPO) tables and algorithms for Form 1. I did them before the PAT was explained and haven’t updated them since, as they didn’t count for marks.

### Form 1 - Panel 2: Creating a new account

The original screenshot predates the username field. Enter a username in the current form as well as the details shown below.

![Creating a new account in the original design](media/image2.png)

#### Input

<table>
<thead>
<tr>
<th colspan="5"><strong>Input</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>Variable Name</strong></td>
<td><strong>Source</strong></td>
<td><strong>Data type</strong></td>
<td><strong>Format</strong></td>
<td><strong>GUI component</strong></td>
</tr>
<tr>
<td>sUsername</td>
<td>Entered during registration</td>
<td>String</td>
<td>1 to 30 characters, unique and without spaces</td>
<td>Edit Box</td>
</tr>
<tr>
<td><ul>
<li><p>sFirstName</p></li>
<li><p>sSurname</p></li>
<li><p>sEnterPW/</p></li>
</ul>
<p>sTPPassword</p></td>
<td>User enters the information using the keyboard</td>
<td>String</td>
<td><p>Length of variables:</p>
<ul>
<li><p>sFirstName = 20</p></li>
<li><p>sSurname = 20</p></li>
<li><p>sPassword = 30</p></li>
</ul></td>
<td>Edit Box</td>
</tr>
<tr>
<td>dBirthDate</td>
<td>User uses the mouse to select a date using a date/time picker</td>
<td>TDate</td>
<td>Short date: yyyy/mm/dd</td>
<td>DateTime picker</td>
</tr>
<tr>
<td>cUserType</td>
<td>User selects whether they are a Learner/ Teacher/ Admin using the mouse and radio group</td>
<td>Char</td>
<td><p>Length = 1. Select a user type before registering.</p>
<p>L: Learner</p>
<p>T: Teacher</p>
<p>A: Admin</p></td>
<td>Radio group box</td>
</tr>
</tbody>
</table>

#### Processing

<table>
<thead>
<tr>
<th colspan="3"><strong>Processing</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>Variable name</strong></td>
<td><strong>Data type</strong></td>
<td><strong>Description</strong></td>
</tr>
<tr>
<td>sUsername</td>
<td>String</td>
<td>The username is used to identify the user when logging in. The program stores the value entered in <code>edtRegUserN</code> when you register.</td>
</tr>
<tr>
<td><p>Password character counters:</p>
<ul>
<li><p>iHigh</p></li>
<li><p>iLow</p></li>
<li><p>iSpecial</p></li>
<li><p>iNumber</p></li>
<li><p>iSpace</p></li>
</ul></td>
<td>Integer</td>
<td>When the user enters sEnterPW, the computer uses a for-loop to determine the number of each type of character that is present.</td>
</tr>
<tr>
<td>sStrength</td>
<td>String</td>
<td>Using the variables above, if-statements determine the strength of the password. Only passwords with “Medium” and “High” strength can be used.</td>
</tr>
<tr>
<td>bEnterPW</td>
<td>Boolean</td>
<td>This variable will be true if the password has strength “Medium” or “High”, and false if it has strength “Low”. The program will check if this variable is true before the user can register an account.</td>
</tr>
</tbody>
</table>

#### Output

<table>
<thead>
<tr>
<th colspan="3"><strong>Output</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>Output</strong></td>
<td><strong>Format</strong></td>
<td><strong>Output component</strong></td>
</tr>
<tr>
<td>Successful registration: Username and Password</td>
<td>Welcome &lt;sFirstName&gt;! The Username you will use to log in is: &lt;sUsername&gt; with Password as: &lt;sEnterPW&gt;</td>
<td>Dialog box</td>
</tr>
<tr>
<td>Password strength</td>
<td>Password strength: &lt;sStrength&gt;</td>
<td>Label</td>
</tr>
<tr>
<td>Password error (contains space, or “Low” strength)</td>
<td>Your password needs to be "Medium" or "High" quality! The password also can't contain a space</td>
<td>Dialog box</td>
</tr>
</tbody>
</table>

#### Other

<table>
<thead>
<tr>
<th colspan="2"><strong>Other components</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>Component</strong></td>
<td><strong>Description</strong></td>
</tr>
<tr>
<td>Bitmap buttons</td>
<td>The “help” buttons are bitmap buttons with kind ‘Help’. They give more information about how the program works, and how to use the program when it is clicked by the user</td>
</tr>
<tr>
<td>Panel</td>
<td>This ‘form’ is made on a panel that can be visible when needed and made invisible when the user successfully created an account. The panel can also be moved out of the way</td>
</tr>
<tr>
<td>Labels</td>
<td>Labels will be used for the heading ‘Create a school account’. It will also be used to mark the edit boxes clearly, so that the user can easily understand what to enter where.</td>
</tr>
<tr>
<td>Image</td>
<td>Click the image to show or hide the password. When the password is hidden, the image looks like this: <img src="media/image3.jpeg" width="21" alt="Password hidden"></td>
</tr>
</tbody>
</table>

#### Validation

<table>
<thead>
<tr>
<th colspan="2"><strong>Validation – Has the information been entered?</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td colspan="2">Error will be displayed with a Dialog Box</td>
</tr>
<tr>
<td><strong>What will be validated</strong></td>
<td><strong>Error</strong></td>
</tr>
<tr>
<td>I will test if the user entered a First Name</td>
<td>You need to enter a First Name to register a new account!</td>
</tr>
<tr>
<td>I will test if the user entered a Password</td>
<td><p>You need to enter a Password to register a new account!</p>
<p>Please remember that your password should be either “Medium” or “High” strength.</p></td>
</tr>
<tr>
<td>I will test if the user entered a Last Name / Surname</td>
<td>You need to enter a Last Name to register a new account!</td>
</tr>
<tr>
<td>I will test if the Birth Date entered is a future date. If it is a future date, the error message will be displayed</td>
<td>You need to enter a past date to register a new account!</td>
</tr>
<tr>
<td>I will test if the user selected an option from the radio group.</td>
<td>You need to select which type of user you are (Learner/Teacher/Admin) to register a new account!</td>
</tr>
</tbody>
</table>

<table>
<thead>
<tr>
<th colspan="2"><strong>Validation – Is the information too long?</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td colspan="2">Error will be displayed with a dialog box</td>
</tr>
<tr>
<td><strong>What will be validated</strong></td>
<td><strong>Error</strong></td>
</tr>
<tr>
<td>I will test if the length of the First Name is longer than 20 characters</td>
<td>Your First Name cannot be longer than 20 characters! Please make it shorter to register an account.</td>
</tr>
<tr>
<td>I will test if the length of the Last Name is longer than 20 characters</td>
<td>Your Last Name cannot be longer than 20 characters! Please make it shorter to register an account.</td>
</tr>
<tr>
<td>I will test if the length of the Password is more than 30 characters</td>
<td><p>Your Password cannot be longer than 30 characters! Please make it shorter to register an account.</p>
<p>Please remember that your password should be either “Medium” or “High” strength.</p></td>
</tr>
</tbody>
</table>

<table>
<thead>
<tr>
<th colspan="2"><strong>Validation – Is the information too short?</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td colspan="2">Error will be displayed with a dialog box</td>
</tr>
<tr>
<td><strong>What will be validated</strong></td>
<td><strong>Error</strong></td>
</tr>
<tr>
<td>I will test if the length of the First Name is shorter than 3 characters</td>
<td>Your First Name cannot be shorter than 3 characters! Please make it longer to register an account.</td>
</tr>
<tr>
<td>I will test if the length of the Last Name is shorter than 3 characters</td>
<td>Your Last Name cannot be shorter than 3 characters! Please make it longer to register an account.</td>
</tr>
</tbody>
</table>

<table>
<thead>
<tr>
<th colspan="2"><strong>Validation – Is the password valid?</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td colspan="2">Error will be displayed using a label underneath the edit box.</td>
</tr>
<tr>
<td><strong>What will be validated</strong></td>
<td><strong>Error</strong></td>
</tr>
<tr>
<td>I will test if the Password contains a space</td>
<td>You may not enter a space</td>
</tr>
<tr>
<td>I will test if a Password is entered</td>
<td>Waiting for Password</td>
</tr>
<tr>
<td>I will test if the strength of the Password is medium or high using predetermined characteristics. If the password’s strength is “Low”, the error message will be displayed</td>
<td><p>Your password needs to be "Medium" or "High" strength!</p>
<p>Please make sure it meets the given characteristics. To find the characteristics, you can click on the "Password Strength Info" button. The error will appear in a dialog box.</p></td>
</tr>
</tbody>
</table>

#### Algorithms to illustrate how data will be processed

**Original design for creating the username**

I originally planned to generate a username from the registration details. This diagram shows that design. The current program checks the username you type and saves it if it is available.

![Generating the username](media/image4.png)

**Testing the strength of the password:**

The aim of this algorithm is to test the strength of the password. If the password isn’t the correct strength, you will not be able to register an account.

![Testing password strength](media/image5.png)

### Form 1 - Panel 1: Logging into an existing account

![Logging in](media/image6.png)

<table>
<thead>
<tr>
<th colspan="5"><strong>Input</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>Variable Name</strong></td>
<td><strong>Source</strong></td>
<td><strong>Data type</strong></td>
<td><strong>Format</strong></td>
<td><strong>GUI component</strong></td>
</tr>
<tr>
<td>sEnterUN</td>
<td>User enters the Username using the keyboard</td>
<td>String</td>
<td><p>Length of variable:</p>
<p>sEnterUN = 1 to 30 characters</p></td>
<td>Edit Box</td>
</tr>
<tr>
<td>sPassword</td>
<td>User enters the Password using the keyboard</td>
<td>String</td>
<td><p>Max Length of variable:</p>
<p>sPassword = 30</p></td>
<td>Edit Box</td>
</tr>
<tr>
<td>cByPass</td>
<td>The admin answers y/n using the keyboard</td>
<td>Char</td>
<td><p>Length:</p>
<p>cByPass = 1</p>
<p>cByPass can only be a Y or N</p></td>
<td>Input Box</td>
</tr>
</tbody>
</table>

<table>
<thead>
<tr>
<th colspan="2"><strong>Components</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>Component</strong></td>
<td><strong>Description</strong></td>
</tr>
<tr>
<td>Label</td>
<td>A Label will be used for the heading ‘Welcome to your school portal’. It will also be used to show the user what they should enter in which edit boxes.</td>
</tr>
<tr>
<td>Edit Boxes</td>
<td><p>The user should enter the username they registered in the username edit box. If it isn’t found in the database, an error message will be displayed.</p>
<p>The user should also enter their Password in the password edit box. If the password doesn’t match the username, an error message will be displayed.</p></td>
</tr>
<tr>
<td>Image</td>
<td>Click the image to show or hide the password. When the password is hidden, the image looks like this: <img src="media/image3.jpeg" width="21" alt="Password hidden"></td>
</tr>
<tr>
<td>Button – Log In</td>
<td>The user clicks Log In after entering their username and password. If both are correct, the next form opens. Otherwise, the user sees an error message.</td>
</tr>
<tr>
<td>Button – Register here</td>
<td>The Register here button will be pressed if the user needs to create a new account, because they don’t have one already.</td>
</tr>
<tr>
<td>Bitmap button - Help</td>
<td>The “help” button is a bitmap button with kind ‘Help’. It gives us more information about how the program works, and how to use the program when it is clicked by the user</td>
</tr>
<tr>
<td>Bitmap button - Close</td>
<td>When the Close button is clicked, the log file will be closed, and then the program will be closed</td>
</tr>
</tbody>
</table>

### Form 2 – Panel 1: Select verification type

![Choosing between an OTP and a captcha](media/image7.png)

<table>
<thead>
<tr>
<th colspan="2"><strong>Components</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>Component</strong></td>
<td><strong>Description</strong></td>
</tr>
<tr>
<td>Label</td>
<td>A Label will be used for the heading ‘Please select an option below to verify your identity:’</td>
</tr>
<tr>
<td>Images</td>
<td>The image components will be used to give the user a visualization of the two options. The OTP will be represented with ****** and the Captcha will be represented with a screenshot of the captcha generator.</td>
</tr>
<tr>
<td>Button – One Time Pin</td>
<td>This button will be one of the primary components that the user will use to select that they want to use the OTP as verification. It will take the user to the OTP panel.</td>
</tr>
<tr>
<td>Button – Text Captcha</td>
<td>This button will be the other primary component that the user will use to select that they want to use the Text Captcha as verification. It will take the user to the Captcha panel.</td>
</tr>
<tr>
<td>Bitmap button - Help</td>
<td>The “help” button is a bitmap button with kind ‘Help’. It gives us more information about how the program works, and how to use the program when it is clicked by the user.</td>
</tr>
</tbody>
</table>

### Form 2 – Panel 2: One-Time PIN

![Decoding the one-time PIN](media/image8.png)

<table>
<thead>
<tr>
<th colspan="2"><strong>Components</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>Component</strong></td>
<td><strong>Description</strong></td>
</tr>
<tr>
<td>Labels</td>
<td><p>A Label will be used for the heading ‘One Time Pin’.</p>
<p>It will also be used to describe what the user should type in the edit box</p></td>
</tr>
<tr>
<td>Image</td>
<td>Use the keypad picture to match each letter to a digit. The picture is a reference, so type your answer in the edit box.</td>
</tr>
<tr>
<td>Rich Edit</td>
<td>A rich edit will be used to show a short description of what the user should do. The help button gives more information, because there isn’t enough space in the rich edit to explain everything.</td>
</tr>
<tr>
<td>Panel</td>
<td>The computer will display the code that the user must decode in the panel.</td>
</tr>
<tr>
<td>Edit Box</td>
<td>Type the six digits in this box. The program rejects non-numeric characters and checks the PIN after the sixth digit.</td>
</tr>
<tr>
<td>Button – Go Back</td>
<td>When the Go Back button is clicked, the user can reselect the method they want to use as verification. It will take them back to Panel 1 of the 2<sup>nd</sup> form.</td>
</tr>
<tr>
<td>Bitmap button - Reset</td>
<td>Reset generates a new six-letter phrase and recalculates the matching PIN. Decode the new phrase before trying again.</td>
</tr>
<tr>
<td>Bitmap button - Help</td>
<td>The “help” button is a bitmap button with kind ‘Help’. It gives us more information about how the program works, and how to use the program when it is clicked by the user.</td>
</tr>
</tbody>
</table>

### Form 2 – Panel 3: Text Captcha

![Typing the captcha](media/image9.png)

<table>
<thead>
<tr>
<th colspan="2"><strong>Components</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>Component</strong></td>
<td><strong>Description</strong></td>
</tr>
<tr>
<td>Labels</td>
<td><p>A Label is used for the heading ‘Text Captcha’.</p>
<p>It is also used to describe what the user should type in the edit box.</p>
<p>On the bottom left of the form, labels will be used to tell the user what letters they should type (capital letters or lowercase letters, and the length of the Captcha)</p></td>
</tr>
<tr>
<td>Image</td>
<td>The image component and its canvas property will be used to create a unique captcha every time. The captcha will be displayed in this component</td>
</tr>
<tr>
<td>Edit Box</td>
<td>The user should enter the Captcha in this edit box. Every time the user enters a key, it will test if it is the correct Captcha. If it is too long, it will give an error message. If it isn’t the correct captcha, a message will be displayed.</td>
</tr>
<tr>
<td>Bitmap button - Reset</td>
<td>If the user wants to regenerate the captcha, they can click here. This bitmap button is kind ‘Retry’.</td>
</tr>
<tr>
<td>Button – Go back</td>
<td>When the Go Back button is clicked, the user can reselect the method they want to use as verification. It will take them back to Panel 1 of the 2<sup>nd</sup> form.</td>
</tr>
<tr>
<td>Bitmap button - Help</td>
<td>The “help” button is a bitmap button with kind ‘Help’. It gives us more information about how the program works, and how to use the program when it is clicked by the user.</td>
</tr>
</tbody>
</table>

### Form 3 – Panel 1: Used by Learners

![Calculating a weighted average](media/image10.png)

<table>
<thead>
<tr>
<th colspan="2"><strong>Components</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>Component</strong></td>
<td><strong>Description</strong></td>
</tr>
<tr>
<td>Labels</td>
<td><p>A Label will be used for the heading ‘Welcome &lt;Name&gt; &lt;Surname&gt;!’ and subheading ‘Calculate your average for a subject below:’</p>
<p>It will also be used to describe what the user should type in the edit boxes.</p>
<p>On the bottom right of the form, a label will be used to show the user the subject, and below it the average for that subject will be displayed (in the Panel).</p></td>
</tr>
<tr>
<td>Panels</td>
<td><p>The average for the subject will be shown in this panel.</p>
<p>Panels are also used to show the percentage the user has for every task.</p></td>
</tr>
<tr>
<td>Edit Boxes</td>
<td>The user will use edit boxes to enter the names of the Tasks.</td>
</tr>
<tr>
<td>Spin Edits</td>
<td>The spin edits will be the primary components that the user will use to enter more information about the task. They are used to enter the user’s mark, the task total, and the weight of the task.</td>
</tr>
<tr>
<td>Button – Calculate Average</td>
<td>When the user clicks this button, it will use a formula to calculate the user’s average for this subject.</td>
</tr>
<tr>
<td>Bitmap button - Close</td>
<td>When the Close button is clicked, the log file will be closed, and then the program will be closed</td>
</tr>
<tr>
<td>Bitmap button - Reset</td>
<td>If the user wants to reset all the components on this panel, they can click here. This bitmap button is kind ‘Retry’.</td>
</tr>
<tr>
<td>Bitmap button - Help</td>
<td>The “help” button is a bitmap button with kind ‘Help’. It gives us more information about how the program works, and how to use the program when it is clicked by the user</td>
</tr>
</tbody>
</table>

### Form 3 – Panel 2: Used by Teachers

![Calculating the class average](media/image11.png)

<table>
<thead>
<tr>
<th colspan="2"><strong>Components</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>Component</strong></td>
<td><strong>Description</strong></td>
</tr>
<tr>
<td>Labels</td>
<td><p>A Label will be used for the heading ‘Welcome &lt;Name&gt; &lt;Surname&gt;!’ and subheading ‘Visualise your class’s results and calculate the class average’</p>
<p>On the bottom left of the form, a label will be used to show the class name, and next to it the average of that class will be displayed (in the Panel).</p></td>
</tr>
<tr>
<td>Button – Add learners</td>
<td>When the user clicks this button, it will allow the user to enter the names, surnames and percentages of users using input boxes. This information will then be displayed in the rich edit.</td>
</tr>
<tr>
<td>Button – Calculate class average</td>
<td>This button will use a formula to calculate and display the class’s average in the label and panel.</td>
</tr>
<tr>
<td>Rich Edit</td>
<td>A rich edit will be used to show the information about the learners. The user will enter this information using input boxes.</td>
</tr>
<tr>
<td>Panel</td>
<td>The class average will be shown in this panel.</td>
</tr>
<tr>
<td>Bitmap button - Close</td>
<td>When the Close button is clicked, the log file will be closed, and then the program will be closed</td>
</tr>
<tr>
<td>Bitmap button - Reset</td>
<td>If the user wants to reset all the components on this panel, they can click here. This bitmap button is kind ‘Retry’.</td>
</tr>
<tr>
<td>Bitmap button - Help</td>
<td>The “help” button is a bitmap button with kind ‘Help’. It gives us more information about how the program works, and how to use the program when it is clicked by the user</td>
</tr>
</tbody>
</table>

### Form 3 – Panel 3: Displayed to Admins

![Viewing the log files](media/image12.png)

<table>
<thead>
<tr>
<th colspan="2"><strong>Components</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>Component</strong></td>
<td><strong>Description</strong></td>
</tr>
<tr>
<td>Labels</td>
<td><p>A Label will be used for the heading ‘Welcome &lt;Name&gt; &lt;Surname&gt;!’ and subheading ‘View Log files:’</p>
<p>It will also be used to describe what the user should type in the edit box, and what the Date Time picker is for.</p></td>
</tr>
<tr>
<td>Date Time Picker</td>
<td>The user will use the Date time picker to tell the system on what date the Log file has been created.</td>
</tr>
<tr>
<td>Edit Boxes</td>
<td>The user will use the edit box to enter time. This time will be the time that the log file was created.</td>
</tr>
<tr>
<td>Button – Load</td>
<td>When the user clicks this button, the system will generate the file name, test if the file exists and then load the file in the Rich Edit</td>
</tr>
<tr>
<td>Rich Edit</td>
<td>A rich edit to display the loaded log file. (As described above)</td>
</tr>
<tr>
<td>Button – Go to Learner panel</td>
<td>This button will take the admin to the Learner panel if they need to test something there. When the admin clicks this button, a back button will be displayed on the form they go to.</td>
</tr>
<tr>
<td>Button – Go to Teacher panel</td>
<td>This button will take the admin to the Teacher panel if they need to test something there. When the admin clicks this button, a back button will be displayed on the form they go to.</td>
</tr>
<tr>
<td>Bitmap button - Close</td>
<td>When the Close button is clicked, the log file will be closed, and then the program will be closed</td>
</tr>
<tr>
<td>Bitmap button - Reset</td>
<td>If the admin wants to reset all the components on this panel, they can click here. This bitmap button is kind ‘Retry’.</td>
</tr>
<tr>
<td colspan="2"><strong>Note:</strong> There is no help button on this panel since the admin should already know everything. They do not need help to use their system…</td>
</tr>
</tbody>
</table>

## Data dictionary

I have looked into using text files to store information about users, such as their usernames and passwords. It seemed far too complicated to use one text file to store this information. Therefore, I decided that I will be using a simple database to store information about the user. I will base my database design on a tutorial by Mr Long, which can be found [here](https://www.youtube.com/watch?v=RIv0XFQJaM8&list=PLxAS51iVMjv8Xl1FfV9GQ2dwhqttUrAT6&index=10).

After some consideration, I will be using text files to store the information the ‘Help’ bitmap buttons should display. These text files will be stored in the program folder and will be used as output when the button is clicked.

Text files will also be used as ‘log’ files. These files will store everything the user does so that the admin can investigate it if something went wrong. Once again, some code for this will be based on a tutorial by Mr Long, which can be found [here](https://www.youtube.com/watch?v=bUpSl3fvPNs). The Captcha will also be stored as a .png file (if the user chose the Captcha), so that the admin can investigate it if something went wrong.

## Extra information

### Premade users in the Database

I created three profiles to test the program. The learner can calculate a subject average, the teacher can calculate a class average and the administrator can view the logs. I used randomly generated names and dates of birth for the learner and teacher.

The [Access database](../UserLoginE.mdb) stores these profiles in `tblData`. The `User_Type` field determines which panel opens after verification.

| Username | Password | First_Name | Last_Name | Birth_Date | User_Type |
| --- | --- | --- | --- | --- | --- |
| MolL2006ain | Bain!Test42 | Molly | Bain | 2006/12/09 | L |
| BeaT1985man | Class!Test7 | Beatrice | Rahman | 1985/02/24 | T |
| PortalAdmin | Log!Test42 | Johan | Nel | 1990/06/14 | A |

- For the **learner (L)**, the three tasks counted 50%, 40% and 10% towards Molly’s final mark of 77%.
- As the **teacher (T)**, I entered six marks for IT Gr10 and got a class average of 64,83%.
- As the **administrator (A)**, I opened the log for 15 October 2021 at 15h31 to check which forms I’d opened.

The dates of birth and passwords are examples. The database stores the accounts. You enter the marks each time you use a calculator.

I recreated the [15 October 2021 log](../Logs/2021_10_15%20at%2015h31.txt) from the screenshot. To see how the program handles a CAPTCHA, load the [8 July 2023 log](../Logs/2023_07_08%20at%2013h19.txt) at `13h19`. I kept the program messages and left out the user input.

### Captcha generator links

I used these websites to help me create the text captcha using the canvas property of an image component:

- [Common Properties and Methods of Canvas](https://docwiki.embarcadero.com/RADStudio/Sydney/en/Common_Properties_and_Methods_of_Canvas)

- [How to draw text with different font formatting to a canvas in Delphi at once?](https://stackoverflow.com/questions/16061328/how-to-draw-text-with-different-font-formatting-to-a-canvas-in-delphi-at-once)

- [Using canvases for Drawing](https://docwiki.embarcadero.com/RADStudio/Sydney/en/Using_Canvases_for_Drawing)

- [Using the properties of the Canvas object](https://www.delphipower.xyz/guide_3/using_the_properties_of_the_canvas_object.html)

### Enable the Database in the Delphi program

If the program crashes when you register or log in on a new computer, check the database connection. The screenshots show my original setup. In this repository the file is called `UserLoginE.mdb`.

1.  Open dmUserLogin_u in the frmLogin_p file manager in the top right (double-click)\
    ![Project Manager with dmUserLogin_u](media/image13.png)

2.  Click on dmUserLogin_u at the top (go to dmUserLogin_u)\
    ![Data module tab](media/image14.png)

3.  Click on ConUserDatabase\
    ![ConUserDatabase component](media/image15.png)

4.  In the ConnectionString property of ConUserDatabase, click on the three dots next to the text field\
    ![ConnectionString in the Object Inspector](media/image16.png)

5.  Select **Use connection string** and click **Build**.\
    ![Building the connection string](media/image17.png)

6.  Click on the three dots next to the **Select or enter a database name** edit box.\
    ![Database name field](media/image18.png)

7.  Click on `UserLoginE.mdb` and click **Open**.\
    ![Selecting the Access database](media/image19.png)

8.  When done, click test connection to make sure the connection was successful, and close the two dialogues.\
    ![Testing the connection](media/image20.png)\
    ![Connection test result](media/image21.png)\
    ![Data Link Properties](media/image22.png)\
    ![Connection string](media/image23.png)

9.  Click on tblData, and in its Active property, make sure that it is activated (Active Property = True).\
    ![tblData component](media/image24.png)\
    ![Active property](media/image25.png)
