## In order to create a new release the following should be done

- Update the package.json version number in master branch
- Run `codefresh-release.yml` pipeline on master branch

## The pipeline will
- Create a new github release
- Compile all defined executables for different architectures and OS
- Push the compiled binaries to the github release
- Push a versioned image to dockerhub under `codefresh/cli` repository
- Push the versioned image as latest too
- Update npm registry with new version