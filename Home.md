This is the boilerplate for new transformers.

## Usage

### Build

To create a new boilerplate, you must:

1. Add your name to `LICENSE.md` and `package.json`
2. Activate Travis CI and Coveralls.
3. Update module name in `package.json` and `README.md`
4. Let the fun begin!

### Update

To update a transform to the latest boilerplate:

1. Create a new `boilerplate` branch
  ```
  git checkout -b boilerplate
  ```

2. Bring in the latest changes from Boilerplate
  ```
  git remote add boilerplate git@github.com:jstransformers/boilerplate.git
  git fetch --all
  git pull boilerplate master
  ```

3. Resolve merge conflicts and update instances of `foo` accordingly
4. Run tests to ensure everything is working
  ```
  npm install
  npm test
  ```
5. Commit your changes and push them up to the `boilerplate` remote
  ```
  git add -A
  git commit
  git push origin boilerplate
  ```
6. Create a Pull Request with the boilerplate update, and dance! :dancer: 