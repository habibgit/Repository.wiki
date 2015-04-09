This Jenkins plugin builds pull requests from GitHub and will report the results directly to the pull request via the GitHub Commit Status API

1. Install GitHub Pull Request Builder.

2. Go to: Manage Jenkins -> Configure System -> section Github Pull Request Builder.

3. Click Advanced

4. Type in Username and password for Github repo at the Username and password field

5. Click Generate access token.

6. Copy token.

7. Paste it to the "Access Token"- field.

8. Move up to section JDK.

9. Type in: JDK Name: OpenJDK.

    Check Install Automatically.
    Install from java.sun.com - Choose newest version.
    Check I agree to the Java SE Development Kit License Agreement.'
    Press link: Please enter your username/password.
    Type in your Oracle username and password.
    If you dont have, go to http://www.oracle.com/index.html and create an account.


10. Press save

11. (Optional) You can add users to the “Admin list”. An admin user is responsible of authorizing a PR build if the PR sender is not included in the white list. You should add yourself to the “Admin list” field, as you are the repository owner.

12. Go back to main menu -> Click on your project -> Configure -> Go down to "Build Triggers"- field.

13. Check GitHub Pull Request Builder.

14. Check Poll SCM.

    Leave it blank.

15. Press save

16. Done

- See more at: http://blog.clinkerhq.com/automatically-building-github-pull-requests/#sthash.hJ78KF4j.dpuf