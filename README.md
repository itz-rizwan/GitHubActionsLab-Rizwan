# GitHubActionsLab-Rizwan

This repository is for ICE 5: GitHub Actions Automated Workflows.

## Workflow 1: Dependent Jobs Workflow

The file `.github/workflows/dependent-jobs.yml` demonstrates job dependencies using the `needs` key.

The jobs run in this order:

1. `build`
2. `test`
3. `deploy`

The `test` job uses `needs: build`, so it waits until the build job finishes. The `deploy` job uses `needs: test`, so it waits until the test job finishes.

## Workflow 2: Multi-Platform Testing Workflow

The file `.github/workflows/multi-platform.yml` demonstrates three independent jobs running on different operating systems.

The jobs are:

1. `ubuntu-job` on `ubuntu-latest`
2. `windows-job` on `windows-latest`
3. `macos-job` on `macos-latest`

These jobs do not use `needs`, so GitHub Actions can run them in parallel when a pull request is opened against the `main` branch.

## Key Concepts Demonstrated

`needs` is used to make one job wait for another job before it starts.

`runs-on` selects the runner operating system for each job.

`env` can be used to create environment variables for workflows, jobs, or steps. This lab focuses mainly on `needs` and `runs-on`.

## Challenges Faced

The main challenge was making sure the first workflow ran in the correct order while the second workflow stayed independent. This was solved by using `needs` only in the dependent jobs workflow and leaving it out of the multi-platform workflow.

Testing the pull request workflow.
