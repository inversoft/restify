## Inversoft REST Client ![semver 2.0.0 compliant](http://img.shields.io/badge/semver-2.0.0-brightgreen.svg?style=flat-square)
Inversoft's REST Client. A simple REST Client to make life simpler when calling REST APIs.

## Java REST Client

### Maven

```xml
<dependency>
  <groupId>com.inversoft</groupId>
  <artifactId>restify</artifactId>
  <version>3.5.1</version>
</dependency>
```

### Building with Gradle

This project uses Gradle on Java 25. [Mise](https://mise.jdx.dev/) installs the pinned Gradle and JDK from `mise.toml`, so there is no Gradle wrapper:

```bash
$ mise install
$ mise exec -- gradle build
```

Or run `gradle` directly in a shell where Mise is active.

Dependencies resolve from AWS CodeArtifact (the `fusionauth-svc` domain). The build fetches a token with the `aws` CLI, running `aws sso login` when needed, or uses `CODEARTIFACT_AUTH_TOKEN` if it is set. To use a profile other than `fusionauth-svc`, set `codeArtifactProfile` in your own `~/.gradle/gradle.properties`.

Run the tests with `gradle test`. To publish a local build to `~/.m2`, run `gradle publishToMavenLocal`.

### Releasing

The version lives in the `VERSION` file. To release, bump `VERSION`, merge it, then push a tag equal to the new version (for example `4.4.1`). The `publish` workflow signs the artifacts and publishes them to CodeArtifact.
