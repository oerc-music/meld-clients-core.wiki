`meld-clients-core` is intended to be included as a library through the dependency list in npm's `package.json` file.

In order for it to install easily in this context, it is pre-built, with built code living in `/lib` and the source code that this is generated from in `/src`. Both versions of the code are stored in the git repo.

## Contributing to the code

Please bear the distinction between `/lib` and `/src` in mind when developing. If you're hacking live, you may chose to hack on `/lib`, but contributions to the repo should have matching code in both directory trees.

## Custom meld-clients-core as a library

If you are editing meld-clients-core and loading it as a library into another app, you may have problems of `npm install` in your app overwriting your changes to meld-clients-core. You can avoid this by using `npm link` [more detail here]