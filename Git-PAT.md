# Git Access using Personal Access Token

Traditionally, interacting with a GitHub repository can be done over SSH, HTTPS, or using a Personal Access Token (PAT). The recommended approach is to use PAT and provides a unified way of access repositories regardless of where access originates. Below are instructions for creating a PAT.

## Person Access Token

Create a Personal Access Token (PAT)

1. Log in to GitHub: <https://github.com/>
2. Top-right, under your user icon, choose Settings

    ![image](https://github.com/jrwhetse/bl-devops-ansible/blob/master/images/gitwiki1.png)

4. On the left frame choose, Developer Settings
5. On the new left frame choose,  Personal access tokens
6. Click the button, Generate new token
7. Give a meaningful name to your token
8. Select the permissions you want to grant the token
9. Most likely you will want all the “repo” permissions

    ![image](https://github.com/jrwhetse/bl-devops-ansible/blob/master/images/gitwiki2.png)

10. Scroll down and click, Generate token
11. !!! Very important!!!
Make sure to copy your new personal access token now. You won’t be able to see it again!
This is the only chance you can use to save/copy this token
12. Email or save the token to a file you can get to later (just you, keep it secure)
13. Done
