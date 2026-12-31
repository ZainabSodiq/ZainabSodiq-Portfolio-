
# How To Deploy a Website on Netlify via GitHub
This guide shows you how to deploy a live website on Netlify with a GitHub repository.

## Requirements
+ An internet browser, such as Chrome
+ A Netlify account
+ A GitHub account
+ A finished `index.html` file

## Steps
### Set up your GitHub account
1. Go to [github.com](http://github.com) and tap **Sign up**.
2. Enter your email, a password and a username. Your username can show in your link, so pick something clean.
3. Verify your email.

### Set up your Netlify account
1. Go to [netlify.com](http://netlify.com) and tap **Sign up**. 
2. Sign up with your email or GitHub. 
3. Confirm your email. 
4. Answer any welcome questions and choose the free plan.

### Create a repository
A repository is a folder that lives online and holds your site files.
1. From your GitHub dashboard, tap **+** at the top right. ![Plus sign](https://raw.githubusercontent.com/ZainabSodiq/ZainabSodiq-Portfolio-/e580b01352810f9c64f3b494d850d6025017c76f/plussign.jpg)

2. Tap **New repository**.
3. Give it a name, such as my-portfolio.
4. Choose your preferred visibility: **Public** or **Private**.
5. Tap **Create repository**. ![Create New Repository](https://raw.githubusercontent.com/ZainabSodiq/ZainabSodiq-Portfolio-/e580b01352810f9c64f3b494d850d6025017c76f/createrepo.jpg)

### Upload your files to the new repository
1. On your new repository page, tap **uploading an existing file**.
2. Tap **choose your files** and select `index.html`.
3. Scroll down and tap **Commit changes**.
4. Check that `index.html` shows in the list.

### Connect your repository to Netlify
1. Login to **Netlify**.
2. Scroll up from your dashboard and tap **Import from Git**
3. Tap **Connect** to connect your repositories in your account or repositories in your entire project.
 Note: GitHub would ask for your password to grant Netlify access to your repository.
5. Pick your **my-portfolio** repository. Netlify will set up your repository.

### Deploy your website
1. From the repository page on Netlify, scroll up and tap **Start building**
2. Once it's done, you'll land on the website overview. Tap **Open it** to view the webpage.

### Change the website name
1. Tap **Manage** at the top bar of the project page.
2. Scroll up and tap **Name and address**
3. Input your preferred name and tap **Save**.

### Change who can see the website
1. Tap **Manage** at the top bar of the project page.
2. Scroll up and tap **Project visibility**
3. Tap **Edit visibility**
4. Select **Public** then, tap **Save**

### Copy your website link
1. Tap **Preview** at the top bar of the project page.
2. Tap the copy icon at the left side of the preview page.		

## Troubleshooting
| :**Problem**:  | :**Fix**:  |
| --- | --- |
| Page not found   | Check the file is named `index.html`.   |
| Page not found on other browsers | Make sure your visibility is set on **Public**.  |
|Repository missing in Netlify | Give Netlify access to it on GitHub. |	

