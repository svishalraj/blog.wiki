# 1. Compilation error during archiving:

This is mainly caused because of two issues
1. Deployment target version
2. Architecture

Ensure that all the deployments targets are in sync with dependent libraries such as 10.2 must be in all the dependent projects.

The architecture should be: **armv7 armv7s x86_64 arm64**