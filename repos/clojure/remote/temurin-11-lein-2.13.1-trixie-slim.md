## `clojure:temurin-11-lein-2.13.1-trixie-slim`

```console
$ docker pull clojure@sha256:36283a592fa755dd42563f54f11f66a35191fe0cea082f45a217a1b80929f363
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `clojure:temurin-11-lein-2.13.1-trixie-slim` - linux; amd64

```console
$ docker pull clojure@sha256:5d3cdf6a80422c11b0236ffd58632f719ef5859c9b67b458be684dc8bc36821c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **197.1 MB (197135236 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b635e0ee78c9f8c705975dd922670cb4a01f5c01d9203253e19569bd4d0be6b8`
-	Default Command: `["lein","repl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 03:12:39 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 19 Dec 2026 03:12:39 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 19 Dec 2026 03:12:39 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 03:12:39 GMT
ENV LEIN_VERSION=2.13.1
# Sat, 19 Dec 2026 03:12:39 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Sat, 19 Dec 2026 03:12:39 GMT
WORKDIR /tmp
# Sat, 19 Dec 2026 03:13:52 GMT
RUN set -eux; apt-get update && apt-get install -y maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Sat, 19 Dec 2026 03:13:52 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Sat, 19 Dec 2026 03:13:52 GMT
ENV LEIN_ROOT=1
# Sat, 19 Dec 2026 03:13:53 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Sat, 19 Dec 2026 03:13:53 GMT
CMD ["lein" "repl"]
```

-	Layers:
	-	`sha256:95e67d9a68c49a4851abf3fb57c4ce47e2062edebb16dd0a4bd711b40f37a13b`  
		Last Modified: Sat, 19 Dec 2026 01:16:39 GMT  
		Size: 29.9 MB (29929815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0797ec30a57d403e7e3bbe83f6a00a67f46db6dce1f46a1141ee9ac068f4d4c7`  
		Last Modified: Sat, 19 Dec 2026 03:15:01 GMT  
		Size: 145.9 MB (145945788 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:091c3d432a22d17312f504995d4321566af3bfff6ed6f2073f623ee62cd1a17e`  
		Last Modified: Sat, 19 Dec 2026 03:14:58 GMT  
		Size: 16.7 MB (16744409 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6d0dec077c48017e21088de9acd09721ac630cc81189c647667e65ba33426276`  
		Last Modified: Sat, 19 Dec 2026 03:14:58 GMT  
		Size: 4.5 MB (4515192 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-11-lein-2.13.1-trixie-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:8c766839bee73d3cd6662818438f172b9cdf78314158f597921e881eb919cd27
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.4 MB (2440178 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9b09bd861d96887a823d5a5ea11776fbe9e93b5e3849550c3756a7b612c0d109`

```dockerfile
```

-	Layers:
	-	`sha256:e15ef73fedfb8df294cbac6a6f0011d396c76641c5964f318bbeafb53dad54f2`  
		Last Modified: Sat, 19 Dec 2026 03:14:57 GMT  
		Size: 2.4 MB (2423818 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e963fe6d7516e3fb788335e32489572b1f3776c3db3b78f9e4366469ea8b398d`  
		Last Modified: Sat, 19 Dec 2026 03:14:57 GMT  
		Size: 16.4 KB (16360 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-11-lein-2.13.1-trixie-slim` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:e335ede849e7c034483102e90edcc632f983f747c03165ef919421362302ed0f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **194.2 MB (194175674 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e614b12c34a8c5169d2dd19ca0ccf3d08267802489260cb2e272725de18215c9`
-	Default Command: `["lein","repl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:48:16 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 19 Dec 2026 02:48:16 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 19 Dec 2026 02:48:16 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 02:48:16 GMT
ENV LEIN_VERSION=2.13.1
# Sat, 19 Dec 2026 02:48:16 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Sat, 19 Dec 2026 03:21:01 GMT
WORKDIR /tmp
# Sat, 19 Dec 2026 03:22:18 GMT
RUN set -eux; apt-get update && apt-get install -y maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Sat, 19 Dec 2026 03:22:18 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Sat, 19 Dec 2026 03:22:18 GMT
ENV LEIN_ROOT=1
# Sat, 19 Dec 2026 03:22:19 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Sat, 19 Dec 2026 03:22:19 GMT
CMD ["lein" "repl"]
```

-	Layers:
	-	`sha256:9ecb652be573c707bd41b8b97f2597c2edd52a5ca421b966f5c8fc8a118ba6ed`  
		Last Modified: Sat, 19 Dec 2026 01:16:50 GMT  
		Size: 30.3 MB (30284291 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3daf3cd45df1cc12a963d4a01475b17ba574cc78d5b83f83914bcb440f853f4d`  
		Last Modified: Sat, 19 Dec 2026 02:49:36 GMT  
		Size: 142.7 MB (142664205 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:37240fbf1e7e4711a08429e38a111d9d0132021a9a1972be9c5e4f9a0c4f1578`  
		Last Modified: Sat, 19 Dec 2026 03:23:03 GMT  
		Size: 16.7 MB (16711970 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f99fdb5954804801cd93ba27cdf983ba02ac2453656e165cc4c253394e302ce3`  
		Last Modified: Sat, 19 Dec 2026 03:23:03 GMT  
		Size: 4.5 MB (4515176 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-11-lein-2.13.1-trixie-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:a1de482faee246c4282e9de3da0f5ecc26646583b7177bd22363e45cf5fecd6c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.4 MB (2439600 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ced1f0b41df813c04b1dad5190bb7ac37e3a930f038c92656f232e4d87c28027`

```dockerfile
```

-	Layers:
	-	`sha256:8432551f18407b638df8b81bd8ad4e297128fccc3287b668037aad1e723bc4aa`  
		Last Modified: Sat, 19 Dec 2026 03:23:03 GMT  
		Size: 2.4 MB (2424074 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e308189b9b5472204631a5ff96abbc75e1a965868c899a6f7273e0e09029f45e`  
		Last Modified: Sat, 19 Dec 2026 03:23:02 GMT  
		Size: 15.5 KB (15526 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-11-lein-2.13.1-trixie-slim` - linux; ppc64le

```console
$ docker pull clojure@sha256:2a229d75c2a790740714bba020828fc3fb7bc9c13aa4bd764af9624b667ae2c2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **187.4 MB (187352488 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:31dcc9e6994d85b840fab287554113d6e4ff304e567498dbae6c84b2d6176b3f`
-	Default Command: `["lein","repl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 10:08:23 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 19 Dec 2026 10:08:23 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 19 Dec 2026 10:08:23 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 10:08:23 GMT
ENV LEIN_VERSION=2.13.1
# Sat, 19 Dec 2026 10:08:23 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Sat, 19 Dec 2026 10:08:24 GMT
WORKDIR /tmp
# Sat, 19 Dec 2026 10:11:11 GMT
RUN set -eux; apt-get update && apt-get install -y maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Sat, 19 Dec 2026 10:11:11 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Sat, 19 Dec 2026 10:11:11 GMT
ENV LEIN_ROOT=1
# Sat, 19 Dec 2026 10:11:15 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Sat, 19 Dec 2026 10:11:15 GMT
CMD ["lein" "repl"]
```

-	Layers:
	-	`sha256:a00ffc9f1441bd3e97b65fb4fe3c14a6963af981adf5b5b920791a131eb2384a`  
		Last Modified: Sat, 19 Dec 2026 01:18:24 GMT  
		Size: 33.7 MB (33738339 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f99a83c65270ca7d0fe31c76f4ebd05fc487bc5a2b2b30c64aef3c925ec44058`  
		Last Modified: Sat, 19 Dec 2026 10:12:56 GMT  
		Size: 132.3 MB (132316753 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1a3fe0e6834b63fcaf107434c864106efa285a5567cf464061ec5d7f7a510e8e`  
		Last Modified: Sat, 19 Dec 2026 10:12:53 GMT  
		Size: 16.8 MB (16782149 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:841adad86243c803b8a998d5eb9ca0413ceb16fc14fa741889259191e7f9e9dd`  
		Last Modified: Sat, 19 Dec 2026 10:12:52 GMT  
		Size: 4.5 MB (4515215 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-11-lein-2.13.1-trixie-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:34df6c1bb1ca212d66009534f115b421078af2ce79c73556bd909e1923f99193
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.4 MB (2439507 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:50e6bfb55acfcc00cf6ad8c71da7f02ecb273be49f9bb6f3383f9eb3ae97b03d`

```dockerfile
```

-	Layers:
	-	`sha256:de5a32f1b689589de24e62503435cdc41fd70a9fd6061bfe0460b970b32439f0`  
		Last Modified: Sat, 19 Dec 2026 10:12:52 GMT  
		Size: 2.4 MB (2423103 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:90d7f8a44f4502b2df7f12b098e8f81273d4f6fa021ab4c9b277e9a259fce5ad`  
		Last Modified: Sat, 19 Dec 2026 10:12:52 GMT  
		Size: 16.4 KB (16404 bytes)  
		MIME: application/vnd.in-toto+json
