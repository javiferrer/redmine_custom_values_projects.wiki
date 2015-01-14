Welcome to the redmine_custom_values_projects wiki!

# Installation

* Clone https://github.com/javiferrer/redmine_custom_values_projects or download zip into  **redmine_dir/plugins/** folder
```
$ git clone https://github.com/javiferrer/redmine_custom_values_projects.git
```
* From redmine root directory, run: 
```
$ rake redmine:plugins:migrate RAILS_ENV=production
```
* Restart redmine

# Usage

* Go to _settings_ within a project.
* Click on _custom fields_ tabs. A list of possible custom fields will appear.
* Click on _New customization_ and select the allowed values for this project. These will be the only values that appears in the issues form.
* You can change the customization at any moment.


