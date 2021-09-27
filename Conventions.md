**Language : English only**
***
## Git
### Branches
#### Sprints
`Sprint_[id of the sprint]`
##### example : 
`Sprint_1`
<br />
#### Feature Branch
`S[id of the sprint]_FB_[short_name_of_the_Feature]`
##### example : 
`S1_fb_my_cool_Feature`
<br />
#### Bugfix Branch
`S[id of the sprint]_BF_[short_name_of_the_Bug]`
##### example : 
`S1_fb_the_Bug`

### Issues
- title : `S[id of the sprint] : [short name of the issue]` 
- description : as you want, be as descriptive as possible, add some example if possible

### Commits
[type] : [description]
example : `add : new class method for doing stuff`
### Pull requests reviews
- pull request can be merged : `OK [: optional description]`
- pull request needs some change : `TO FIX : [description of what, specify the commit(s)]`
- pull request refused : `DENIED : [description of why]`

***

## Java
- adds some javadoc to methods (at least title, params description and return description if needed)
- PLEASE PUTS BRACKETS AFTER THE KEYWORD : 
```JAVA
if (...) { 
   ...
}
```
- `nameOfTestsShouldBeInCamelCaseAndVeryDescriptive() { ... }`