Assignment Overview: 

The assignment forms an essential component of your final grades for the course. The assignment will be evaluated and graded by your instructor.   

This assignment is graded out of a total of twenty marks and will constitute 10% of your final module grade. The scoring for each question is provided at the beginning of the question. 

The scope of this assignment spans material covered in pre-recorded lectures, group discussions, and live sessions.

The tasks in this assignment must be carried out on your local machine. 


Total time estimated for assignment completion: 3-4 hours. 

Assignment deliverable: 

You must submit a single PDF file containing the solutions to the following two questions.

Please note this is NOT a GROUP exercise. You are required to work on this assignment on your own.

Do not share solutions or copy them from classmates.


No. of attempts: 2

Assignment Task:

Question 1: Git & GitHub Workflow (10 Marks)

Demonstrate a complete Git workflow starting from a local repository, performing version control operations (including branching and merging), and finally pushing the repository to a public GitHub repository.

Step 1: Local Repository Setup (2 Marks)

Create a project folder on your local machine

Add at least:

index.html

about.html

Initialize a Git repository inside this folder

Do NOT create the repository on GitHub first. 

Step 2: Git Workflow Execution (4 Marks)

Perform the following tasks in sequence. The repository history must clearly reflect each step:

Record the initial state of the project with a commit

Modify one of the HTML files and create a second commit

Create a new branch named feature

Switch to the feature branch

Make changes to any file and commit them to the feature branch

Switch back to the main branch

Merge the feature branch into the main branch

Display the commit history showing all changes

Note that the repository history should show multiple commits and branch activity. 

Step 3: .gitignore Implementation (1 Mark)

Create a .gitignore file 

Configure it to ignore:

.log files

Any one folder (e.g., temp/)

Step 4: Undo Operation using Git (1 Mark)

Make an additional commit

Undo the last commit using an appropriate Git operation

Show the effect on the repository state

Step 5: GitHub Integration (1 Mark)

Create a public repository on GitHub

Connect your local repository to GitHub

Push your complete repository to GitHub

Mention the URL of this repository in your submission

Note that the GitHub repository must be public, and the commit history on GitHub should verify all operations performed

Step 6: Command Documentation File (1 Mark)

Create a file named git_commands.txt and include this file in your submission. This file must include:

All Git commands used during the assignment

A brief explanation (1-2 lines) for each command


Question 2: Test Case Design (10 Marks)

Design test cases for a given application by identifying different input scenarios and expected outcomes.

Application Scenario: You are testing a Login System with the following inputs:

Username

Password

Login button

Functional Requirements

Username must not be empty

Password must be at least 6 characters long

Valid username and password allow a successful login

Invalid credentials should display an error message

After 3 consecutive failed login attempts, the account should be locked

Step 1: Create a Test Case Table 

Create a test case table with the following columns:

Test Case ID

Test Scenario

Input Data

Expected Output

Note:

You must include at least 5 test cases

Ensure the table is properly formatted and readable

Example

For a valid login scenario:

Test Case ID: TC_01

Test Scenario: Valid login with correct username and password

Input Data: Username = user1, Password = pass123

Expected Output: Login successful

Important Requirements

Your test cases must ensure:

Coverage of all functional requirements

Inclusion of valid and invalid scenarios

Inclusion of edge cases, such as:

Empty username

Empty password

Password length less than 6 characters

Password length equal to 6 characters

Clear and precise expected outputs (avoid vague terms like “error shown”)

Proper structure and readability
