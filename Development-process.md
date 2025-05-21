## Issues

Issues are everything from enhancements to bugs to requests for additional information. All work done on the repo is directly tied to issues.

Before writing an issue, check if someone else has already described the issue you are planning to write. If yes, review and add additional information if needed. If no, use the issue templates to provide a clear description of the issue.  

[Nice discussion on writing issues](https://github.com/orgs/community/discussions/147722)

## Prioritization

Issues will be labeled as high, low, or wont priority. 

- High priority issues will be addressed as soon as possible.
- Low priority issues will be addressed/reassessed as high priority tasks are completed. 
- Wont issues will be reassessed as time allows.

Prioritization will be determined by collaborators via mscw rules: 
- **must** - This is critical to project success and should be addressed now
- **should** - This is important and should be addressed soon
- **could** - This should be addressed at some point
- **won't** - This will not happen in this development cycle.


## git workflow

This repository uses a [trunk-based workflow](https://www.atlassian.com/continuous-delivery/continuous-integration/trunk-based-development) to ensure only working code get pushed to `main`. Flag branches are created from `main` and merged back into `main` via pull requests.

 - main branch contains the production code and releases are created after pull requests into main
 - `flag/new_branch` branch contains a feature, fix, or enhancement   
    **Flag Types**   
    - feature - new component to be added to code base i.e. a new data stream - feature/new_data_stream
    - fix - correction to code that is not working as expected - fix/something_thats_wrong
    - enhancement - an improvement to an existing component of the code base i.e. refactoring data validation to make it run more efficiently - `enhancement/make_code_fast`


Each branch should should address a specific issue or issue type (e.g. out dated taxonomy causing problems across multiple taxa).  Functional tests should be created via github actions that ensure the code runs as expected. 
Be kind to the people reviewing your code. 

## Pull request acceptance Criteria

- Any functions written are documented with formal documentation tags (roxygen, doctest, etc) and stored in appropriate folder (/R, Code/Code_dev, etc)
- Code runs in the targets framework
- Code is sufficiently documented to allow users familiar with the project to understand functions and processes.
- Code passes functional tests run either in a CI environment (github actions) or on an project member’s machine. 
- Functional tests ensure that code meets requirements laid out in specific tasks.

## Releases - Code Versioning

Code is released after merging pull requests that modify the data pipeline. The primary function of releases in this repository is to create a versioned instance of the code base. Data sources used to compile to the Virion dataset are not necessarily captured because of size constraints.  If the Virion data file is small enough, it may be attached to a release.  

## Data Versioning

Virion is a dynamic data set and users should record which version of the data they are using for analysis. Data are commited to the `gh-pages` branch after daily runs of the `compile virion targets`. Commit history for the gh-pages branch can be found [here](https://github.com/viralemergence/virion/commits/gh-pages/). You can get the permanent link to a specific version of a file by following the instructions [here](https://docs.github.com/en/repositories/working-with-files/using-files/getting-permanent-links-to-files#press-y-to-permalink-to-a-file-in-a-specific-commit). The permanent link will look something like `https://github.com/viralemergence/virion/blob/844e325b02e2c82ef629ebde7b86b6200c6e62d3/Virion.csv.gz` .

Links to the most recent version of the data can be found in the readme. 



