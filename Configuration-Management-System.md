# Overview

This implements and demonstrates test cases in Git-based CMS.

This document includes
* [Requirements](#Requirements)
* [Analysis](#Analysis)
* [Benefits of CMS](#Benefits-of-CMS)
* [Test Cases](#Test-Cases)

## Requirements

Test cases will be created to demonstrate how the following situations are handled in the CMS and related processes:

* Code check out
* Code check in
* Code snapshot (or release point)
* Code in development by two users, first one checks out code, second checks out code, makes changes and checks in, first makes changes and needs to check in
* Code changes need to be rolled back to a previous level
* One developer is working on a new version, one is fixing bugs in a previous release

## Analysis

This is to keep track every change made regardless of how big or small they are. It is to avoid and identify any inconsistencies and be able to roll back in case of bug issues. It also helps rolling out updates and deploying new features to applications easier. CMS also allows for modification of settings and rights. This way, we can appropriately configure and apply access rights to each user and groups.

## Benefits of CMS

Some of these benefits include:

* Prevent issues, and avoid more complicated, expensive repairs in the future
* Make sure that test and production environments match
* Can accurately replicate an environment with the correct configurations and software

## Test Cases

**1. Code Checkout**

**Description:** A developer is checking out any code changes into main branch.

**Precondition:** The developer must have access to the repository.

**Assumption:** The repository is hosted through GitHub.

**Test Steps:**

The following will be followed when checking out code changes from the main branch:

1. Do `git fetch` and `git prune` to check if there are inconsistencies between local repository and remote repository
2. Do `git pull` to ensure local repository is updated and matches the remote repository
------------------
**2. Code Deployment**

**Description:** A developer deploying code changes into main branch.

**Precondition:** The developer must have access to the repository.

**Assumption:** The repository is hosted through GitHub, and a continuous integration pipeline already exists

**Test Steps:**

The following will be followed before any changes will be deployed to the main branch:

1. Do `git fetch` and `git prune` to check if there are inconsistencies between local repository and remote repository
2. Do `git pull` to ensure local repository is updated and matches the remote repository
3. Create a feature branch from the main branch
4. Make code changes and save
5. Push to the featured branch
6. Ensure there are no conflicts
7. Create a pull request (PR)
8. Check if PR passes the continuous integration pipeline – build, run unit test, run integration test, run regression test
9. Once PR passes the pipeline, PR must have at least two code reviewers or two code owners
10. Merge pull request and deploy
------------------
**3. Code in Development by Two User**

**Description:** Two developer deploying code changes into main branch.

**Precondition:** The developer must have access to the repository.

**Assumption:** The repository is hosted through GitHub, and a continuous integration pipeline already exists

**Test Steps:**

The following will be followed:

1. Do `git fetch` and `git prune` to check if there are inconsistencies between local repository and remote repository
2. Do `git pull` to ensure local repository is updated and matches the remote repository
3. Create a feature branch from the main branch
4. Make local changes and save
5. Do `git fetch` and `git prune` to check if there are inconsistencies between local repository and remote repository
6. Do `git pull` to ensure local repository is updated and matches the remote repository
------------------
**4. Code Changes Roll Back**

**Description:** Code changes needs to be rolled back to previous level

**Precondition:** The developer must have access to the repository.

**Assumption:** The repository is hosted through GitHub, and code changes have already been deployed

**Test Steps:**

The following will be followed when checking out code changes from the main branch:

1. Do `git log` to display or manage commits
2. Verify and obtain the hash of the commit to be reverted
3. Do `git revert [hash]`
