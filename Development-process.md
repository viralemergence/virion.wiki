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

Code is released after merging pull requests that modify the data pipeline. The primary function of releases in this repository is to create a versioned instance of the code base. Data sources used to compile to the Virion dataset are not necessarily captured because of size constraints.   

Virion uses semantic versioning. 

-    Changes including changing field names, changing field types, other breaking changes, OR major changes to the data themselves (e.g. moving away from the NCBI taxonomy) will result in a major release bump (1.0.0 -> 2.0.0)
-    Non-breaking changes that impact end users - changes to capitalization, correcting or refining values, etc - will result in a minor release bump (1.0.0 -> 1.1.0)
-    Non-breaking changes that do not end-users - fixes, refactoring functions, updating descriptions, adding examples, modifying templates, etc - will result in a patch release bump (1.0.0 -> 1.0.1)




