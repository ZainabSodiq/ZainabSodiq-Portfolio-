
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
3. Confirm your email. Your account is up for use.

### Create a repository
A repository is a folder that lives online and holds your site files.
1. From your GitHub dashboard, tap **+** at the top right. 
![Plus sign](https://raw.githubusercontent.com/ZainabSodiq/ZainabSodiq-Portfolio-/e580b01352810f9c64f3b494d850d6025017c76f/plussign.jpg)  
*Figure 1: Shows the + button on the GitHub dashboard.*  

2. Tap **New repository**.
3. Give it a name, such as my-portfolio.
4. Choose your preferred visibility: **Public** or **Private**.
5. Tap **Create repository**. 
![Create New Repository](https://raw.githubusercontent.com/ZainabSodiq/ZainabSodiq-Portfolio-/e580b01352810f9c64f3b494d850d6025017c76f/createrepo.jpg)  
*Figure 2: Shows the Create a new repository screen.* 

### Upload your files to the new repository
1. On your new repository page, tap the **+** sign to upload files. 
![plussign-upload-files.jpg](https://raw.githubusercontent.com/ZainabSodiq/ZainabSodiq-Portfolio-/ZainabSodiq-patch-1/plussign-upload-files.jpg)  
*Figure 3: Shows the + menu for uploading files in a repository.*

2. Tap  **uploading an existing file**.
3. Tap **choose your files** and select `index.html`. 
![github-upload-files.jpg](https://raw.githubusercontent.com/ZainabSodiq/ZainabSodiq-Portfolio-/ZainabSodiq-patch-1/github-upload-files.jpg)  
*Figure 4: Shows the home page for uploading files.*

4. Scroll down and tap **Commit changes**.
5. Check that `index.html` shows in the list.

### Connect your repository to Netlify
1. Login to **Netlify**.
2. Scroll up from your dashboard and tap **Import from Git** 
![import-from-git-option.jpg](https://raw.githubusercontent.com/ZainabSodiq/ZainabSodiq-Portfolio-/ZainabSodiq-patch-1/import-from-git-option.jpg)  
*Figure 5: Shows 'Import from Git' tab.*

3. Tap **Connect** to connect your repositories in your account or repositories in your entire project. 
![connect-github-provider.jpg](https://raw.githubusercontent.com/ZainabSodiq/ZainabSodiq-Portfolio-/ZainabSodiq-patch-1/connect-github-provider.jpg)  
*Figure 6: Shows selector with GitHub and Entire Connect buttons.*

 Note: GitHub would ask for your password to grant Netlify access to your repository.
4. Pick your **my-portfolio** repository. Netlify will set up your repository.
![repo-setup-summary.jpg](https://raw.githubusercontent.com/ZainabSodiq/ZainabSodiq-Portfolio-/ZainabSodiq-patch-1/repo-setup-summary.jpg)  
*Figure 7: Shows setup summary for the selected repository.*

### Deploy your website
1. From the repository page on Netlify, scroll up and tap **Start building** 
![start-building-button.jpg](https://raw.githubusercontent.com/ZainabSodiq/ZainabSodiq-Portfolio-/ZainabSodiq-patch-1/start-building-button.jpg)  
*Figure 8: Sows the lower half of setup screen with Keys and secrets and Start building.*

2. Once it's done, you'll land on the website overview. Tap **Open it** to view the webpage.

### Change the website name
1. Tap **Manage** at the top bar of the project page. 
![manage-settings-menu.jpg](https://raw.githubusercontent.com/ZainabSodiq/ZainabSodiq-Portfolio-/ZainabSodiq-patch-1/manage-settings-menu.jpg)  
*Figure 9: Shows the manage drawer with Name and address and Who can see it.*

2. Scroll up and tap **Name and address**
3. Input your preferred name and tap **Save**. ![change-app-name.jpg](https://raw.githubusercontent.com/ZainabSodiq/ZainabSodiq-Portfolio-/ZainabSodiq-patch-1/change-app-name.jpg)  
*Figure 10: Shows the Domains / App name input field with Save button.*

### Change who can see the website
1. Tap **Manage** at the top bar of the project page.
2. Scroll up and tap **Project visibility** 
![project-visibility.jpg](https://raw.githubusercontent.com/ZainabSodiq/ZainabSodiq-Portfolio-/ZainabSodiq-patch-1/project-visibility.jpg)  
*Figure 11: Shows the Project visibility screen showing Private status and Edit visibility.*

3. Tap **Edit visibility**
4. Select **Public**  
![select-public.jpg](https://raw.githubusercontent.com/ZainabSodiq/ZainabSodiq-Portfolio-/ZainabSodiq-patch-1/select-public.jpg)  
*Figure 12: Shows the visibility options screen with Public selected.*

5. Tap **Save** 

![save-visibility.jpg](https://raw.githubusercontent.com/ZainabSodiq/ZainabSodiq-Portfolio-/ZainabSodiq-patch-1/save-visibility.jpg)  
*Figure 13: Shows the Applies to options and Save button.*

### Copy your website link
1. Tap **Preview** at the top bar of the project page.
2. Tap the copy icon at the left side of the preview page. 
![preview-live-site.jpg](https://raw.githubusercontent.com/ZainabSodiq/ZainabSodiq-Portfolio-/ZainabSodiq-patch-1/preview-live-site.jpg)  
*Figure 14: Shows the Preview screen and copy-link icon for the live site.*		

## Troubleshooting
| **Problem**  | **Fix**  |
| --- | --- |
| Page not found   | Check the file is named `index.html`.   |
| Page not found on other browsers | Make sure your visibility is set on **Public**.  |
|Repository missing in Netlify | Give Netlify access to it on GitHub. |	

