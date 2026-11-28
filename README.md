# Selenium Jenkins Demo

This Maven project uses Selenium WebDriver and JUnit to sign in to SauceDemo in headless Chrome. The test passes when the **Products** heading appears. The Jenkins pipeline checks out the GitHub repository, runs the test, and publishes its JUnit report.

## 1. Run locally on macOS

Install missing tools through Homebrew. IntelliJ IDEA and Chrome must also be available on the Mac.

```sh
brew install openjdk@21 maven
brew install --cask google-chrome  # If Chrome is missing

export JAVA_HOME="$(brew --prefix openjdk@21)/libexec/openjdk.jdk/Contents/Home"
export PATH="$JAVA_HOME/bin:$PATH"
mvn --version
mvn clean test
```

Run the commands from the folder containing `pom.xml`. To run from IntelliJ, open that Maven project, choose JDK 21 as the project SDK, reload Maven, and run `LoginTest` from the gutter. If IntelliJ asks for the JDK location, use the `JAVA_HOME` path above. Selenium Manager sets up a compatible ChromeDriver when download access is available. The first run needs access to Maven Central and ChromeDriver downloads, and every run needs access to SauceDemo.

Check for `Tests run: 1, Failures: 0, Errors: 0` and `BUILD SUCCESS` before continuing.

## 2. Publish to GitHub

Create an empty public repository named **SeleniumJenkinsDemo** at [github.com/new](https://github.com/new). Leave the README, license, and gitignore options unselected. From the project folder, initialize and commit if the folder is not already a Git repository.

```sh
git init -b main
git add .gitignore README.md pom.xml Jenkinsfile src/test/java/LoginTest.java
git commit -m "Add Selenium login test and Jenkins pipeline"
```

Replace `YOUR_USERNAME` with your GitHub username and authenticate with your Git credential manager if prompted.

```sh
git remote add origin https://github.com/YOUR_USERNAME/SeleniumJenkinsDemo.git
git push -u origin main
```

Verify the public repository shows `pom.xml`, `LoginTest.java`, and `Jenkinsfile` on `main`.

## 3. Configure Jenkins and capture the result

```sh
brew install jenkins-lts
brew services start jenkins-lts
```

Open [Jenkins](http://localhost:8080), complete the first-run setup, and verify the **Git**, **Pipeline**, and **JUnit** plugins are installed. Run the job on the Mac with Chrome, JDK 21, and Maven.

Create a **Pipeline** job named `Selenium-GitHub-Test` with these settings.

| Setting | Value |
| --- | --- |
| Definition | Pipeline script from SCM |
| SCM | Git |
| Repository URL | `https://github.com/YOUR_USERNAME/SeleniumJenkinsDemo.git` |
| Credentials | None for the public repository |
| Branch Specifier | `*/main` |
| Script Path | `Jenkinsfile` |

Save the job and click **Build Now**. In **Console Output**, confirm that Jenkins checks out `main`, Maven reports one test with zero failures and errors, and Jenkins ends with `Finished: SUCCESS`. Open **Test Result** to verify `LoginTest.testLogin` passed. The GitHub repository URL, Jenkins Console Output, and Test Result together show the work required for the practical.
