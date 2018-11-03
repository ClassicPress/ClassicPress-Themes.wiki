This is an example that we should adapt to our specific needs.

The site theme is bundled with a compilation script - `compile-and-build.sh` - that can automatically minify and unify assets to single files. 

## Usage 

Inside the `/classicpress-susty-child` theme folder, run `./compile-and-build.sh` to compile and build the files.


`$ ./compile-and-build.sh production` (compiles, builds and commits with the message `compile and send to production`)


## Assets File Structure

* assets  
  * css  
  * js  
    * app (contains all custom scripts) 
    * conditional (custom scripts that run conditionally)
    * lib (3rd party scripts)
* dist
    * css
    * js

## Compilation Functionality

### Javascript 
* Files under the `/app` folder will be unified to `/dist/js` on a single file called `app.min.js`
* Files under the `/lib` folder will be unified to `/dist/js` on a single file called `lib.min.js`
* Files under the `/conditional` folder will be minified to `/dist/js/conditional` and kept separate

### CSS
* Files under the `/css` folder will be unified to `/dist/css` on a single file called `app.min.css`.