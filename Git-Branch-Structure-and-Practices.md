Making branches in your project is important for organization and collaboration.  Keeping a well thought out structure with your branches will allow teams to be productive and will prevent most problems when building a release.  To understand each branch, let's look at a basic structure of branches.

<img src='https://raw.githubusercontent.com/PrestonSogeti/pictures/master/GitDiagram.png' width='600px'>

# Master / Production

Merge from: **Hotfix, Staging**

Merge to: **Nothing**

The master branch (also sometimes called production) contains the latest stable release of your project.  Changes are rarely made to this branch and should only happen when you are about to have a new release. You should **NEVER** commit directly to this branch.

# Hotfix

Merge from: **Nothing**

Merge to: **Master, Staging, Testing**

The Hotfix branch is created when there is an issue in your master branch that must be fixed immediately.  It is a carbon copy of the master branch and is used for testing a fix before merging back into master.  A second hotfix branch is sometimes created when doing bug fixes for the staging branch. The hotfix branch is typically deleted once the fix has been made.

# Staging

Merge from: **Testing, Hotfix**

Merge to: **Master, Testing**

The staging branch is an demo ready build of your project that is very close to becoming a stable release.  When the testing phase has begun, no new features are to be merged into staging and only bug fixes should be made at this point.  Merging to testing is rare and is only done once the testing phase is finished.

# Testing

Merge from: **Development, Hotfix**

Merge to: **Development, Staging**

The testing branch is the transition from making features to doing bug fixes and testing.  Testers in the team will use this branch to test the new features and find bugs.  Once the testing is complete, it is merged into staging.

# Development

Merge from: **User, Feature**

Merge to: **User, Feature, Testing**

The development branch is the most recent unstable build of your project.  When the branch is close to stable and ready for testing, it will be merged into the staging branch. The user branch will typically merge into the development branch when the user is ready to add their changes to the project. It is important that the feature and user branches are up to date with development to prevent conflicts when merging.

# Feature

Merge from: **User, Development**

Merge to: **User, Development**

A feature branch is created when a planned feature is a large addition to the project.  The feature branch will be a carbon copy of the development branch.  This feature may have it's own team with it's own tasks in order to be completed.  The feature branch will typically have it's own user branches as well.  Once the new feature is complete, it is to be merged into development.

# User

Merge from: **Development, Feature**

Merge to: **Development, Feature**

As a developer, the user branch is your own personal branch to do work in.  A majority of your commits will be made while working in this branch.  It is important that you keep your branch up to date with the development / feature branch in order to prevent conflicts down the line.