### SCSS folder
On the root of your project (ex: client/), create a new folder named `scss`. This folder will contain all of your scss scripts that you don't want to compile (ex: variables, mixins, abstract classes, etc...).
I recommand you to adopt this king of structure :
```
scss
├── colors.scss      <- contains all of your colors variables
├── fonts.scss       <- contains all of your fonts variables and imports
├── mixins.scss      <- contains all of your mixins
├── variables.scss   <- import colors.scss and fonts.scss + contains all others variables
└── main.scss        <- import variables.scss and contains all the css
```

Keep the `css`directory and put inside the scss files that you want to compile. I recommand you to create a single new file named `main.scss` which will just import the necessaries scss files to compile. It's the entry point and fasten compilation.

```scss
@import '../scss/main';
```

You can change this directory's name with the variable ```SCSS_SRC = `${this.APP_SRC}/scss`;``` into project.config.ts

### App folder
Your app folder must contain all of your angular components. If a component require a style, simply create a scss file with its name (ex: home.component.scss).

Then, you could import your variables and write your css:
```scss
@import '../../../scss/variables';

:host {
  // put your code here
  color: $color-red; // ex: imported from variables.scss
}
```