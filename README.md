<!--
Licensed to the Apache Software Foundation (ASF) under one
or more contributor license agreements.  See the NOTICE file
distributed with this work for additional information
regarding copyright ownership.  The ASF licenses this file
to you under the Apache License, Version 2.0 (the
"License"); you may not use this file except in compliance
with the License.  You may obtain a copy of the License at

  http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing,
software distributed under the License is distributed on an
"AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY
KIND, either express or implied.  See the License for the
specific language governing permissions and limitations
under the License.
-->

# Trino Connector for Apache Doris

[![License](https://img.shields.io/badge/license-Apache%202-4EB1BA.svg)](https://www.apache.org/licenses/LICENSE-2.0.html)
[![Join the Doris Community at Slack](https://img.shields.io/badge/chat-slack-brightgreen)](https://join.slack.com/t/apachedoriscommunity/shared_invite/zt-11jb8gesh-7IukzSrdea6mqoG0HB4gZg)

## Trino Doris Connector

Trino Doris Connector provides Trino access to Apache Doris through Doris FE metadata, query planning, and Arrow Flight SQL data reads.

This connector currently targets Trino 481 and requires JDK 25 for build and runtime compatibility with that Trino line.

## License

[Apache License, Version 2.0](https://www.apache.org/licenses/LICENSE-2.0)

## How to Build

You need to copy `custom_env.sh.tpl` to `custom_env.sh` before build if you need to customize `JAVA_HOME` or `MVN_BIN`.

```shell
git clone git@github.com:apache/doris-trino-connector.git
cd doris-trino-connector/trino-doris-connector
./build.sh
```

You can also build directly with Maven:

```shell
mvn clean package
```

The plugin distribution is generated under:

```text
trino-doris-connector/target/trino-doris-connector-*-plugin.tar.gz
trino-doris-connector/target/trino-doris-connector-*-plugin.zip
```

## Installation

Unpack the generated plugin archive into Trino's plugin directory:

```shell
mkdir -p ${TRINO_HOME}/plugin/doris
tar -xzf trino-doris-connector/target/trino-doris-connector-*-plugin.tar.gz \
  -C ${TRINO_HOME}/plugin/doris \
  --strip-components=1
```

Create a catalog file such as `${TRINO_HOME}/etc/catalog/doris.properties`:

```properties
connector.name=doris
doris.fenodes=127.0.0.1:8030
doris.jdbc-url=jdbc:mysql://127.0.0.1:9030
doris.username=root
doris.password=
```

Optional properties:

```properties
doris.flight-sql-port=0
doris.largeint-mapping=VARCHAR
doris.max-splits-per-query=64
doris.min-tablets-per-split=1
doris.flight-sql-connection-pool-enabled=true
doris.flight-sql-connection-pool-size=8
doris.flight-sql-connection-idle-timeout-seconds=300
```

## Report Issues Or Submit Pull Requests

If you find any bugs, feel free to file a [GitHub issue](https://github.com/apache/doris/issues) or fix it by submitting a [pull request](https://github.com/apache/doris/pulls).

## Contact Us

Contact us through the following mailing list.

| Name | Scope |  |  |  |
|:-----|:------|:--|:--|:--|
| [dev@doris.apache.org](mailto:dev@doris.apache.org) | Development-related discussions | [Subscribe](mailto:dev-subscribe@doris.apache.org) | [Unsubscribe](mailto:dev-unsubscribe@doris.apache.org) | [Archives](https://mail-archives.apache.org/mod_mbox/doris-dev/) |

## Links

* Doris official site - <https://doris.apache.org>
* Developer Mailing list - <dev@doris.apache.org>. Mail to <dev-subscribe@doris.apache.org>, follow the reply to subscribe the mail list.
* Slack channel - [Join the Slack](https://join.slack.com/t/apachedoriscommunity/shared_invite/zt-11jb8gesh-7IukzSrdea6mqoG0HB4gZg)
