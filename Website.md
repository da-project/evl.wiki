### Principle

The website generation is organized as follows. There is a specific EVL website project that is not inside the EVL main project.  
The website is a [hugo](https://gohugo.io) static website based on the [docsy](https://themes.gohugo.io/themes/docsy/) theme.

The website is managed like this:
- The website pages are generated using **hugo** from the sources.
- The pages are copied into the EVL main project *docs* directory so that they become *github pages* at the next push.
- The Javadoc pages generated in the EVL project by **maven** are copied into the EVL project *docs/apidocs* directory so that they become *github pages*.

Concretely if the website must be updated, go to the EVL website project directory and run *deploy.sh* with the EVL project directory, e.g.:
```
$ ./deploy.sh ../evl
```
Then you can commit and push the EVL project and the *github pages* will be automatically regenerated.

### New EVL version

Do not forget to update the website before creating a release to the EVL project.


### Maintenance

As the website depends on **hugo** and **docsy**, they sometimes must be updated. **Docsy** also depends on **npm** packages that must be sometimes updated: autoprefixer, postcss, postcss-cli.

Important note 16/07/21:  
Docsy is broken after update of all the pre-cited components.  
It can be solved: remove third argument true from the call to *bg-gradient-variant* (bootstrap function).
