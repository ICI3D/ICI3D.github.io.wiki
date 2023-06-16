Your ICI3D bio is populated from the content in the `_data/team/surname.yml` file on [this repo](https://github.com/ICI3D/ICI3D.github.io). 

You can update your ICI3D bio at any time by [creating a pull request](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request) with the new content.

Please make sure that, at a minimum, the following YAML tags are defined in your bio file:

- **name** - formatted as "Firstname Surname, highest degree"
- **type** - a generic descriptor of the type of bio being provided (can be any of the following: director/core/workshop/observer/mentor/former/founding/inactive; lowercase)
- **role** - a description of your role within ICI3D; for most people this will be something like "Faculty Member, MMED clinic" or "MMED Mentor"
- **position** - your position title at your home institution; Title Case
- **affiliation** - your home institution; Title Case
- **img** - the location of the image file to display next to your name, relative to `assets/img`; default for those who do not yet have a profile picture is `transmission.png`
    - profile pictures can be added as `assets/img/team/surname.png` or `assets/img/team/surname.jpg`
    - pictures should be square images and closely cropped around your face (preferably with a neutral background)
- **bio** - a short overview of your current situation and career trajectory

Faculty and mentors are also encouraged to include additional information, such as degree info and selected publications. These are defined as nested lists, and you can include as many of each as you like. See below example for formatting.

```
degrees:
  - degree: PhD
    discipline: Environmental Science, Policy, and Management
    institution: UC Berkeley
    year: 2012
  - degree: AB
    discipline: Ecology and Evolutionary Biology
    institution: Princeton University
    year: 2006
papers:
  - title: The statistical power and validity of Ebola vaccine trials in Sierra Leone - A simulation study of trial design and analysis
    authors: <b>Bellan</b>, <b>Pulliam</b>, <b>Pearson</b>, Champredon, Fox, Skrip, Galvani, Gambhir, Lopman, <b>Porco</b>, Meyers, <b>Dushoff</b>
    link: https://doi.org/10.1016/s1473-3099(15)70139-8
    journal: Lancet Infectious Diseases
    year: 2015
  - title: Extra-couple HIV transmission in sub-Saharan Africa - a mathematical modelling study of survey data
    authors: <b>Bellan</b>, Fiorella, Melesse, Getz, <b>Williams</b>, <b>Dushoff</b>
    link: https://doi.org/10.1016/S0140-6736(12)61960-6
    journal: The Lancet
    year: 2013
```