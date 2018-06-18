# First Time Setup

## Initial Requirements
* Download Visual Studio Community 2017 with the included packages:
   * ASP.NET and Web Development
   * .Net Desktop Development
   * Data Storage and Processing
* Get membership to the SogetiCincinnati Github Organization
* Get access to the project's Trello board

## Setup Steps
1. Open Visual Studio and go to Team Explorer. Or click View -> Team Explorer. 
2. If it does not say Connect, click the dropdown and select Connect. Once there, click Clone. 

![Team Explorer]( https://github.com/SogetiCincinnati/WikiAssetsForStaffingPlanner/blob/master/FirstTimeSetup/TeamExplorer.JPG )

3. Enter the Github Repository URL, confirm the default path is where you want to create a local repository, then click Clone. This is the Git URL: https://github.com/SogetiCincinnati/SogetiStaffingPlanner.git

![Team Explorer Clone New](https://github.com/SogetiCincinnati/WikiAssetsForStaffingPlanner/blob/master/FirstTimeSetup/TeamExplorerWMenu.JPG)

4. It will take a moment to load, then double click the .sln file to load the project.

![Solution Explorer](https://github.com/SogetiCincinnati/WikiAssetsForStaffingPlanner/blob/master/FirstTimeSetup/SelectSolution.JPG)

5. In Web.Config, it should show the DB connection string as seen in the picture below. This is to protect the string from being publicly viewable on github. Get the connection string from the Trello board and drop the connectionString.config into the [yourrepo]\SogetiStaffingPlanner folder. 

![Web.Config](https://github.com/SogetiCincinnati/WikiAssetsForStaffingPlanner/blob/master/FirstTimeSetup/webconfig.JPG)
![File Explorer](https://github.com/SogetiCincinnati/WikiAssetsForStaffingPlanner/blob/master/FirstTimeSetup/FileExplorer.JPG)

6. Build and run the project, and the project should open up a window in your default browser showing the website.
7. If all builds and runs correctly, the last step is to create your own branch to start working on features. This is done in Team Explorer by clicking on the Connect header, and switching to Branches.

![Team Explorer Branches](https://github.com/SogetiCincinnati/WikiAssetsForStaffingPlanner/blob/master/FirstTimeSetup/TeamExplorerBranches.JPG)

8. Click New Branch, and name a new branch your name (First Name and Last Initial is fine), then click Create Branch.

![Team Explorer New Branch](https://github.com/SogetiCincinnati/WikiAssetsForStaffingPlanner/blob/master/FirstTimeSetup/NewBranch.JPG)

9. Once the branch creates, you will see the dev branch unbold, and the [yourname] branch become bold. This means you have checked out the [yourname] branch, and all changes made to the project will track there. 

![Team Explorer Branch Checkedout](https://github.com/SogetiCincinnati/WikiAssetsForStaffingPlanner/blob/master/FirstTimeSetup/YournameBranch.JPG)

10. You are all set to start working!
