This is the Boilerplate to create and update JSTransformers.

## Usage

### Create

To create a new JSTransformer:

1. Download Boilerplate with git
  ```
  git clone https://github.com/jstransformers/boilerplate.git
  cd boilerplate
  ```

2. Remove the git directory to remove all history
  ```
  rm -rf .git
  ```

3. Update module name in `package.json` and `README.md`
4. Create a new GitHub repository without initializing with a `README.md`
5. Push up your new JSTransformer to GitHub
  ```
  git init
  git remote add origin git@github.com:jstransformers/jstransformer-NAMEHERE.git
  git push origin master
  ```

6. Activate Travis CI and Coveralls
7. Let the fun begin!

### Update

To update a transform to the latest boilerplate:

1. Bring in the latest changes from Boilerplate
  ```
  git pull https://github.com/jstransformers/boilerplate.git master
  ```

2. Add all changes
  ```
  git add -A
  ```

3. Create a new branch
  ```
  git checkout -b boilerplate
  ```

4. Resolve all conflicts
5. Run tests to ensure everything is working
  ```
  npm install
  npm test
  ```

6. Commit your changes and push them up to the `boilerplate` remote
  ```
  git add -A
  git commit
  git push origin boilerplate
  ```

7. Create a Pull Request with the boilerplate update, and dance! :dancer: 