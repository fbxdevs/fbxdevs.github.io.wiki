## Welcome to the fbxdevs.github.io wiki!

This wiki is to help newcomers who are interested in helping develop our website get started.

### About the website

Our website is built using ReactJS and Bootstrap as the primary front-end frameworks, and all of the sources are compiled using Gulp. If you are unfamiliar with any of these, we highly recommend checking out some tutorials/explanations before diving in.

#### Front-End Tutorials

* [Official ReactJS tutorial](https://reactjs.org/tutorial/tutorial.html)
* [CodeCademy tutorial](https://www.codecademy.com/learn/react-101)
* [LearnCode.academy ReactJS video series](https://www.youtube.com/watch?v=MhkGQAoc7bc&list=PLoYCgNOIyGABj2GQSlDRjgvXtqfDxKm5b)
* [Bootstrap container and layout overview](https://getbootstrap.com/docs/3.3/css/#overview-container)
* [Bootstrap components](https://getbootstrap.com/docs/3.3/components/)
* [React-Bootstrap library tutorial](https://react-bootstrap.github.io/getting-started/introduction) (This is once you have an idea of how Bootstrap is used, and overrides the regular Bootstrap components)

#### Gulp tutorials

* [CSS-Tricks Gulp setup and usage tutorial](https://css-tricks.com/gulp-for-beginners/)

#### Getting started

Once you are ready to start development on the website you will need to install NodeJS and yarn. Here are the following commands to install them based on your operating system:

|Operating System|Command|
|---|---|
|Mac|?|
|Linux (Arch)|`sudo pacman -S nodejs yarn`|
|Windows|?|

Once they are installed, make sure that you have the most up-to-date version of NodeJS by executing the following:

```bash
yarn global add n
sudo n stable
```

Finally, clone the repo, `cd` to its directory, and run the following two commands:

```bash
yarn
yarn start
```

This will install all dependencies for the project, build it, serve it to your default browser, and listen for changes to any of the development files. When any changes are detected, it will automatically rebuild the changed files. If you  install the [LiveReload](http://livereload.com/#download) extension for your browser, then it will even automatically reload the changes in your browser!