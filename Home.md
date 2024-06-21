Step-by-Step Git Commands for Creating a Pull Request

1. Initialize a New Repository
First, navigate to the directory where you want to create your project, and then run:


git init

This initializes a new Git repository.

2. Stage All Files for the Initial Commit
Next, stage all files in the current directory for the initial commit:

git add .

3. Make the Initial Commit
Commit the staged files with a message:


git commit -m "Initial commit"

4. Add a Remote Repository
Add a remote repository to push your local repository to GitHub. Replace `your-username` and `repository-name` with your GitHub username and repository name:

git remote add origin https://github.com/Tharunkumar05/21CSR229.git

5. Push the Initial Commit to the Remote Repository
Push the initial commit to the remote repository on the `main` branch:

git push -u origin main

6. Create a New Branch
Create and switch to a new branch for your changes. Replace `b1` with your branch name:

git checkout -b b1

7. Make Changes
Create a new file or make changes. For example, create a new file named `text.txt`:

touch text.txt

8. Stage the Changes
Stage the new file:

git add .

9. Commit the Changes
Commit the staged changes with a message:

git commit -m "Add text.txt"

10. Push the New Branch to the Remote Repository
Push the new branch to the remote repository:

git push origin b1

11. Switch Back to the Main Branch
Switch back to the `main` branch:

git checkout main


12. Create a Pull Request on GitHub
1. Go to your repository on GitHub.
2. You should see a prompt to compare & pull request for your recently pushed branch `b1`.
3. Click on "Compare & pull request".
4. Fill out the pull request form with a title and description of your changes.
5. Click "Create pull request".

13. Merge the Pull Request on GitHub
1. Go to the "Pull requests" tab in your GitHub repository.
2. Select the pull request you just created.
3. Review the pull request to ensure it is correct.
4. Click "Merge pull request".
5. Confirm the merge by clicking "Confirm merge".

14. Update Your Local Repository
After the pull request is merged, update your local `main` branch:

git pull origin main


Summary of Git Commands

1. `git init`
2. `git add .`
3. `git commit -m "Initial commit"`
4. `git remote add origin https://github.com/Tharunkumar05/21CSR229.git`
5. `git push -u origin main`
6. `git checkout -b b1`
7. `touch text.txt`
8. `git add .`
9. `git commit -m "Add text.txt"`
10. `git push origin b1`
11. `git checkout main`
12. On GitHub: Compare & pull request, create pull request, and merge the pull request.
13. `git pull origin main`

Following these steps will help you create and merge a pull request on GitHub.

Screenshots for Pull request
![Screenshot (114)](https://github.com/Tharunkumar05/21CSR229/assets/93645370/bfea1d05-53f6-4161-86b5-b8c6971dca8d)
![Screenshot (115)](https://github.com/Tharunkumar05/21CSR229/assets/93645370/3130809d-281d-473f-a3e1-6b3e99cd98d4)
![Screenshot (116)](https://github.com/Tharunkumar05/21CSR229/assets/93645370/2f480954-a236-434f-9b4a-86756662fd94)
![Screenshot (117)](https://github.com/Tharunkumar05/21CSR229/assets/93645370/67a0595e-0df8-4bc7-98e8-a451bcfef024)
![Screenshot (118)](https://github.com/Tharunkumar05/21CSR229/assets/93645370/a5f8b2b2-b477-44e8-9c28-942d89856929)
![Screenshot (119)](https://github.com/Tharunkumar05/21CSR229/assets/93645370/3699d76e-04a9-4685-906a-4109785c14d4)



