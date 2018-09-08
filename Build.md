# maven
## [appengine maven plugin](https://cloud.google.com/appengine/docs/java/tools/maven)
**mvn clean install** - build the app

**mvn appengine:devserver** - running the app in devsever - http://localhost:8080/

**mvn appengine:update** - uploading app to production App Engine
- to change appengine app, or credentials, execute: **gcloud auth login** in Google Cloud SDK Shell

## [frontend maven plugin](https://github.com/eirslett/frontend-maven-plugin)

**mvn frontend:gulp** - executes the gulp build defined in pom

# idea
setup **Google AppEngine Dev Server** plugin
- tab **Server** -> **Application server** -> **Configure** -> add libraries from mavenrepo

> ..\.m2\repository\com\google\appengine\appengine-java-sdk\1.9.22\appengine-java-sdk\appengine-java-sdk-1.9.22\lib\shared\appengine-local-runtime-shared.jsr

> ..\.m2\repository\com\google\appengine\appengine-java-sdk\1.9.22\appengine-java-sdk\appengine-java-sdk-1.9.22\lib\shared\el-api.jar

> ..\.m2\repository\com\google\appengine\appengine-java-sdk\1.9.22\appengine-java-sdk\appengine-java-sdk-1.9.22\lib\shared\jsp-api.jar

> ..\.m2\repository\com\google\appengine\appengine-java-sdk\1.9.22\appengine-java-sdk\appengine-java-sdk-1.9.22\lib\shared\servlet-api.jar

- Open browser

> http://localhost:8080

- Artifact to deploy

> yourappartifact:war exploded

- Before launch

1. Run Maven Goal 'yourapp: clean:clean'
2. Run Maven Goal 'yourapp: package'
3. Make
4. Build 'yourappartifact:war exploded' artifact