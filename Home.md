Welcome to the devstix.github.io wiki!

To build a user site using create-react-app

1. Initialize a react app
```
npx create-react-app {username}.github.io
```

2. Add gh pages as a dev dependency
```
cd {username}.github.io
npm install gh-pages --save-dev
```

3. Update homepage property in `package.json`
```
{
  "name": "{username}.github.io",
  "version": "0.1.0",
+ "homepage": "https://{username}.github.io",
  "private": true,
```

4. Update scripts section in `package.json`
```
"scripts": {
+   "predeploy": "npm run build",
+   "deploy": "gh-pages -b main -d build",
```

5. Add git remote and setup a `dev` branch for development

````
git remote add origin git@github.com:{username}/{username}.github.io.git
git checkout -b dev
git push -u origin dev
```

6. Build and deploy your site
```
npm run deploy
```

This should build and push the static site related resources into the "main" branch (as we setup in step 4)

In your github repo settings on github.com, update
- default branch to `dev`
- Pages branch to deploy from main
