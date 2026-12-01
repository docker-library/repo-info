## `clojure:temurin-27-lein-2.13.1-bookworm`

```console
$ docker pull clojure@sha256:9e92669337204c3977edacae583f71886683efad8ef25baf679ffa46b230a3a6
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `clojure:temurin-27-lein-2.13.1-bookworm` - linux; amd64

```console
$ docker pull clojure@sha256:1734370e5c8b6caf8fa63f58750c488cc0de9eda737d41eb15f63ac063c23c15
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **166.8 MB (166835230 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a35f253f34ecc041e9720ede716221c0aceee766a1595313adae4f2781286d2f`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1795392000'
# Mon, 30 Nov 2026 20:15:28 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 20:15:28 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 30 Nov 2026 20:15:28 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 20:15:28 GMT
ENV LEIN_VERSION=2.13.1
# Mon, 30 Nov 2026 20:15:28 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Mon, 30 Nov 2026 20:15:28 GMT
WORKDIR /tmp
# Mon, 30 Nov 2026 20:16:47 GMT
RUN set -eux; apt-get update && apt-get install -y make maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Mon, 30 Nov 2026 20:16:47 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Mon, 30 Nov 2026 20:16:47 GMT
ENV LEIN_ROOT=1
# Mon, 30 Nov 2026 20:16:48 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Mon, 30 Nov 2026 20:16:48 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Mon, 30 Nov 2026 20:16:48 GMT
ENTRYPOINT ["entrypoint"]
# Mon, 30 Nov 2026 20:16:48 GMT
CMD ["repl"]
```

-	Layers:
	-	`sha256:1e6e7ca511b93bafc42241ad75a24d3a61d0ff7191dfcd2337b8c61b142d978b`  
		Last Modified: Tue, 24 Nov 2026 03:39:45 GMT  
		Size: 48.5 MB (48526379 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:862b9734b457c7f578090e5f7e807e423a808c20a72e23948473a3256b8ac561`  
		Last Modified: Mon, 30 Nov 2026 20:17:14 GMT  
		Size: 93.6 MB (93649615 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:137d8ea19a48f83cbb4330072721f61c89bc2256e6988eed4b10d2d18f8391bd`  
		Last Modified: Mon, 30 Nov 2026 20:17:12 GMT  
		Size: 20.1 MB (20143117 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d4de30ca6e83ee4867c9d0b163f0a173a3dba617b3fc321e2ac50b0eecb8644d`  
		Last Modified: Mon, 30 Nov 2026 20:17:11 GMT  
		Size: 4.5 MB (4515191 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f5fac5967b069879fff8260950df67786a985f7cac2146883481b1e1edf1f960`  
		Last Modified: Mon, 30 Nov 2026 20:17:11 GMT  
		Size: 896.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-27-lein-2.13.1-bookworm` - unknown; unknown

```console
$ docker pull clojure@sha256:ad17b02678a126796a255a6870f9d1aa1145a3a843206bcf5901d5c10e96566d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.3 MB (4271277 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6d5683be4f4d8b1cba16474277b15d3fc18e62a6755f3186b986a274f93ee6c7`

```dockerfile
```

-	Layers:
	-	`sha256:3238e34f44a1e51fee561463378f4376dd136f00de8f7eff86b14a54434f00ae`  
		Last Modified: Mon, 30 Nov 2026 20:17:11 GMT  
		Size: 4.3 MB (4252300 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ed831e28f9b6d99c1e8c8fc48117cbfffc6fd2bd2abec44660ff77d99bc749f4`  
		Last Modified: Mon, 30 Nov 2026 20:17:10 GMT  
		Size: 19.0 KB (18977 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-27-lein-2.13.1-bookworm` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:294dfc051dbd8680861bda47eb3855db3c108a09fd4779cb429d193c08cd05f8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **165.6 MB (165567670 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d7afef8dd731aacb2a4a204da795454e689087a5f698bd78ddac0c08990baab7`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1795392000'
# Mon, 30 Nov 2026 20:21:27 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 20:21:27 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 30 Nov 2026 20:21:27 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 20:21:27 GMT
ENV LEIN_VERSION=2.13.1
# Mon, 30 Nov 2026 20:21:27 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Mon, 30 Nov 2026 20:21:27 GMT
WORKDIR /tmp
# Mon, 30 Nov 2026 20:22:49 GMT
RUN set -eux; apt-get update && apt-get install -y make maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Mon, 30 Nov 2026 20:22:49 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Mon, 30 Nov 2026 20:22:49 GMT
ENV LEIN_ROOT=1
# Mon, 30 Nov 2026 20:22:51 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Mon, 30 Nov 2026 20:22:51 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Mon, 30 Nov 2026 20:22:51 GMT
ENTRYPOINT ["entrypoint"]
# Mon, 30 Nov 2026 20:22:51 GMT
CMD ["repl"]
```

-	Layers:
	-	`sha256:5253071eb43403aa847239c81e354ab7f008a222e5f909eb323f9db555504a95`  
		Last Modified: Tue, 24 Nov 2026 03:39:43 GMT  
		Size: 48.4 MB (48412261 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8f8c2e6174873d3cecf50f5212051969a6ef41a698f89161b1b135c25810528c`  
		Last Modified: Mon, 30 Nov 2026 20:23:14 GMT  
		Size: 92.7 MB (92662917 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2228ce1d0507ed1d210d6cfb4c004357c9d9e8284b91b7ad1a96fde2c3ea1064`  
		Last Modified: Mon, 30 Nov 2026 20:23:13 GMT  
		Size: 20.0 MB (19976367 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8c7d88d2abcb0ffc8c989151a79f025dc21b3304236bdbfbf14ed192aa9eb626`  
		Last Modified: Mon, 30 Nov 2026 20:23:12 GMT  
		Size: 4.5 MB (4515197 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ecf4ac9200b14eade368767a61594ba35aeb8071946a12455f0aad9218d6d505`  
		Last Modified: Mon, 30 Nov 2026 20:23:12 GMT  
		Size: 896.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-27-lein-2.13.1-bookworm` - unknown; unknown

```console
$ docker pull clojure@sha256:b5950f201955f52e721d9030bf07f131a1eaa70a7208310f40b9e67cc7273259
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.3 MB (4271058 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7b9b822ec6ff605a912b79000ea6f2c3434f78ae6383f07010ef4490305f07b9`

```dockerfile
```

-	Layers:
	-	`sha256:0963aac51bd241130045e4c8fc74296bc33835bd00ee54ea003c221d307720c4`  
		Last Modified: Mon, 30 Nov 2026 20:23:12 GMT  
		Size: 4.3 MB (4251936 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:55377d13e8cb414e67b9321c26481be2d8e4bf9175d6732da2edf659e69d8866`  
		Last Modified: Mon, 30 Nov 2026 20:23:11 GMT  
		Size: 19.1 KB (19122 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-27-lein-2.13.1-bookworm` - linux; ppc64le

```console
$ docker pull clojure@sha256:0a5d58ff17abf4b520d8600f8381e1b7d4eb48678637f7b7bda196f4ba869f30
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **169.2 MB (169174469 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:91eca701538faabf85f74d55bc5ddd1b605528681592578c02665b8b93a32b87`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'bookworm' '@1795392000'
# Tue, 24 Nov 2026 13:08:35 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Tue, 24 Nov 2026 13:08:35 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Tue, 24 Nov 2026 13:08:35 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 24 Nov 2026 13:08:35 GMT
ENV LEIN_VERSION=2.13.1
# Tue, 24 Nov 2026 13:08:35 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Tue, 24 Nov 2026 13:08:35 GMT
WORKDIR /tmp
# Tue, 24 Nov 2026 13:11:48 GMT
RUN set -eux; apt-get update && apt-get install -y make maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Tue, 24 Nov 2026 13:11:48 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Tue, 24 Nov 2026 13:11:48 GMT
ENV LEIN_ROOT=1
# Tue, 24 Nov 2026 13:11:53 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Tue, 24 Nov 2026 13:11:54 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Tue, 24 Nov 2026 13:11:54 GMT
ENTRYPOINT ["entrypoint"]
# Tue, 24 Nov 2026 13:11:54 GMT
CMD ["repl"]
```

-	Layers:
	-	`sha256:936a6a1e0c40eccb1f23047919ed843c0c969e4e372431764e94fd25b358e9c4`  
		Last Modified: Tue, 24 Nov 2026 03:39:19 GMT  
		Size: 52.4 MB (52368504 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:732ff8f4ca1196b65fef769c8e14593bd1aec841247c097cf9f07f3eb8f9ab45`  
		Last Modified: Tue, 24 Nov 2026 13:12:40 GMT  
		Size: 91.9 MB (91933328 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:02e7fb76a71d1f1e1551633826e23dec750fedff25e07d08a1f0dd8f41519664`  
		Last Modified: Tue, 24 Nov 2026 13:12:38 GMT  
		Size: 20.4 MB (20356474 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:73d24e3300008c535f334463390fbdfa80657aca1d1decf85121c5767a8d5f96`  
		Last Modified: Tue, 24 Nov 2026 13:12:38 GMT  
		Size: 4.5 MB (4515233 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:20ba749671d6ae3061f67c9a500303b0041c671e6a193a3d9890d2b6f832f39b`  
		Last Modified: Tue, 24 Nov 2026 13:12:37 GMT  
		Size: 898.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-27-lein-2.13.1-bookworm` - unknown; unknown

```console
$ docker pull clojure@sha256:397aaf4e72b81bb777d378e7713f7db97fb23c26c6757e6b1d9ba72a7eb2ddc2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.3 MB (4255280 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:50d8e7fad5366feec68a902737cbe08f793891b8788d1fa69e8a39bfcbf12738`

```dockerfile
```

-	Layers:
	-	`sha256:28af4c5d16eb0a6033f6c72803535d434478aa2a5f152b4484dad389c22c7338`  
		Last Modified: Tue, 24 Nov 2026 13:12:38 GMT  
		Size: 4.2 MB (4236248 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:421ac9cdbd778a1ceafad586019116325827189e10da4dd1c3ba4144cd6ea943`  
		Last Modified: Tue, 24 Nov 2026 13:12:37 GMT  
		Size: 19.0 KB (19032 bytes)  
		MIME: application/vnd.in-toto+json
