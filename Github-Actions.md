Overview of Github Actions

Currently everything runs in one github action. 


Description of each gha file

[main.yml](https://github.com/viralemergence/virion/blob/c6f6b8ae25b56372134276a5830925a7a6976982/.github/workflows/main.yml)

### jobs: Genbank

sets up R and julia on ubuntu, installing necessary packages and dependencies. Runs R code and uses upload-artifact - [docs for artifacts](https://docs.github.com/en/actions/writing-workflows/choosing-what-your-workflow-does/storing-and-sharing-data-from-a-workflow) - to add a preliminary genbank csv to the workflow.

### jobs: Finish

Depends on GenBank job - merges clean files, does some high level checks, and spits out a csv