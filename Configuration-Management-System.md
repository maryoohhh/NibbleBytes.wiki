# Overview

This implements and demonstrates test cases in Git-based CMS.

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