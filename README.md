[![Maven Central](https://img.shields.io/maven-central/v/io.github.shroman/log4j-fluency.svg?label=Maven%20Central)](https://search.maven.org/search?q=g:%22io.github.shroman%22%20AND%20a:%22log4j-fluency%22)
[![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](https://raw.githubusercontent.com/shroman/log4j-fluency/main/LICENSE)

[Fluency](https://github.com/komamitsu/fluency) appender. Requires Java 17 or newer.

### Test

Use JDK 17 or newer and Docker Compose. Start Fluentd before running the suite:

```sh
export FLUENTD_LOG_DIR="$PWD/build/fluentd-log"
mkdir -p "$FLUENTD_LOG_DIR"
chmod 777 "$FLUENTD_LOG_DIR"
docker compose up --detach --wait
./gradlew test
docker compose down
```

The log directory must be writable by the Fluentd container. Without
`FLUENTD_LOG_DIR`, the tests and Compose use `/tmp/fluentd/log`.

### Install

#### Gradle

```kotlin
implementation("io.github.shroman:log4j-fluency:${appenderVersion}")
```

### Configure

```
packages = org.apache.logging.log4j.core,io.github.shroman.logging.log4j.fluency.appender

rootLogger.appenderRef.Fluency.ref = Fluency

appender.Fluency.name = Fluency
appender.Fluency.type = Fluency
appender.Fluency.tag = tag1
appender.Fluency.filter.threshold.type = ThresholdFilter
appender.Fluency.filter.threshold.level = WARN

# optionally, for Treasure Data
appender.Fluency.apikey = xxx
```
