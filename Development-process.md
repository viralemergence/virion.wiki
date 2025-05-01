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

- Any functions written are documented with roxygen tags and stored in /R folder
- Code runs in the targets framework
- Code is sufficiently documented to allow users familiar with the project to understand functions and processes.
- Code passes functional tests run either in a CI environment (github actions) or on an project member’s machine. 
- Functional tests ensure that code meets requirements laid out in specific tasks.


