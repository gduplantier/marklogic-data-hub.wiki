Want to define environment properties that can be used for substitution in your configuration? 

# Create property in gradle.properties
Your property must have "ml" as a prefix in order to automatically be added to the list of tokens for substitution in your configuration.

**mlMyProperty=myValue**

In your configuration use the variable as indicted below.

'''json
"data-directory": "%%mlCustomForestDirPath%%"
...

Read the [wiki page on customizing forest data paths](https://github.com/marklogic/marklogic-data-hub/wiki/Customizing-Forest-Configurations) for an example.