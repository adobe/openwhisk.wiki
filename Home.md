## Purpose

The [Adobe I/O CLI](https://github.com/adobe/aio-cli) [App plugin](https://github.com/adobe/aio-cli-plugin-app) uses the [Openwhisk](https://github.com/apache/openwhisk) [standalone jar](https://github.com/apache/openwhisk/blob/master/core/standalone/README.md) for local debugging.

This repo is only used for tagging the Openwhisk repo at the point we generate the .jar from, since official Openwhisk releases are infrequent to track for generating the .jar.

## Tag Format

The tags are in the form of `standalone-v{NUMBER}` where `{NUMBER}` is increasing, starting with the number `1`.

## Steps

1. Tag a version:
```
git tag -a standalone-v{NUMBER} -m 'Adobe I/O CLI App plugin standalone jar'
```

2. Generate the standalone .jar
```
./gradlew :core:standalone:build
```

3. Upload `bin/openwhisk-standalone.jar` to Adobe's bintray with a target path of `openwhisk/standalone-v{NUMBER}`

4. Publish the .jar

5. Grab the download URL to the .jar

6. Create a Github Release [based on the tag](https://github.com/adobe/openwhisk/tags), and paste the download URL in the release, with a description on what's changed, if possible (especially for a bug fixed)

7. Update the [App plugin](https://github.com/adobe/aio-cli-plugin-app/blob/3266273ce70e70707d4a5ad14930e54ed28f6279/src/lib/owlocal.js#L47) with the new download URL




