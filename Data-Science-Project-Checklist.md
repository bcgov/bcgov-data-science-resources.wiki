# Are We Done Yet? A Checklist for Data Science Projects

Data Science is the process of extracting value from data through reproducible and auditable processes ([thank you UBC's Master of Data Science program for the well articulated definition](https://ubc-mds.github.io/vision/)).

Here is a draft checklist of considerations that may help data scientists or data science teams gauge if a project is reproducible, auditable and communicable to a broad range of stakeholders. 


## Scientific

- Have you adequately cleaned and quality assured your data?
- Has your code and any models used been peer-reviewed?
- Have you related your results back to your pre-defined research questions?


## Reproducibility

- Have you used git or some other version control system?
- Is the file structure in your project directory organized in a logical and easy to follow manner?
- Can your project be run using only a few lines of code without manual tweaking of file paths?
- Have other people successfully been able to run your code?
- Are the versions of the datasets used for the project defined and documented?
- Are the versions of tools (i.e. software, packages and modules) used for the project defined and documented?

## Documentation

- Did you generate a README and documentation in clear, plain language?
- Is code appropriately commented with an emphasis on why coding decisions were made rather than how?
- Are functions and utilities thoroughly documented with examples and unit tests provided?
- Has attribution and licence details been provided for raw data sources

## Document Management

- Have you removed any transitory documents from the project?
- Has your code been backed up to a remote location? Options here may include bcgov GitHub (assuming appropriate permissions are in place) or a local area network (LAN) or other location?

## Partners

- Have project partners reviewed and signed off on outputs?
- Have the project partners provided confirmation that the project is complete?
