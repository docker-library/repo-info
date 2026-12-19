## `clojure:temurin-21-lein-2.13.1-bookworm`

```console
$ docker pull clojure@sha256:12fb94cbf28aef8930f9926bb63ac114dfa7ab24e9adced714f94634a096cb3f
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `clojure:temurin-21-lein-2.13.1-bookworm` - linux; amd64

```console
$ docker pull clojure@sha256:2576838d950c90ea99927b4d0b62522f2bf439132978d8c6d5e159890d026c24
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **231.6 MB (231623254 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:059c675913492008a397286f41cd6a9aad2bc7ba1326fc1377078d8210e369fe`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["repl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 03:15:25 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 19 Dec 2026 03:15:25 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 19 Dec 2026 03:15:25 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 03:15:25 GMT
ENV LEIN_VERSION=2.13.1
# Sat, 19 Dec 2026 03:15:25 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Sat, 19 Dec 2026 03:15:25 GMT
WORKDIR /tmp
# Sat, 19 Dec 2026 03:16:32 GMT
RUN set -eux; apt-get update && apt-get install -y make maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Sat, 19 Dec 2026 03:16:32 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Sat, 19 Dec 2026 03:16:32 GMT
ENV LEIN_ROOT=1
# Sat, 19 Dec 2026 03:16:33 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Sat, 19 Dec 2026 03:16:33 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Sat, 19 Dec 2026 03:16:33 GMT
ENTRYPOINT ["entrypoint"]
# Sat, 19 Dec 2026 03:16:33 GMT
CMD ["repl"]
```

-	Layers:
	-	`sha256:7a0f09ed50fc45b7720dfd8e71b473402e44de0efabdc9f035e153a488a19033`  
		Last Modified: Sat, 19 Dec 2026 01:15:57 GMT  
		Size: 48.5 MB (48533776 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4b52d9a6b4e6818878de30c57fe4d3803d175e5cb61c7c6aa81eede2004a8ebd`  
		Last Modified: Sat, 19 Dec 2026 03:17:28 GMT  
		Size: 158.4 MB (158440957 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d7469b8b21742f2cd78c0bac6d6049e465c699c26830c6fdbca527a177e4d8c4`  
		Last Modified: Sat, 19 Dec 2026 03:17:26 GMT  
		Size: 20.1 MB (20132414 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bd8bf9f125c664bddafad20517d0d00f17b85d7fce74b991c0107ce6a21794ce`  
		Last Modified: Sat, 19 Dec 2026 03:17:25 GMT  
		Size: 4.5 MB (4515177 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8406fbe65d0f175d5f47f0e6d2ff44e72feb59eb16ea867e3eb77dac77e6bc7a`  
		Last Modified: Sat, 19 Dec 2026 03:17:25 GMT  
		Size: 898.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-21-lein-2.13.1-bookworm` - unknown; unknown

```console
$ docker pull clojure@sha256:c39ee87f04226c4cdb35fe7a514298e306240d8dee6de21a36b0e6017577e971
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.3 MB (4340496 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fe53099c4e192cbbb8de59b86385667df2a48d8cbcca49d367fe72d8c5f69af5`

```dockerfile
```

-	Layers:
	-	`sha256:4f314a5de912b0a0cb93f70b67d3b69599d0c778da1659860ff274fe342dee12`  
		Last Modified: Sat, 19 Dec 2026 03:17:25 GMT  
		Size: 4.3 MB (4321512 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:da24f0817de43bb72051392ef2f02d8abe9c63fcd6344dfe8af46cd2778056dc`  
		Last Modified: Sat, 19 Dec 2026 03:17:25 GMT  
		Size: 19.0 KB (18984 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-21-lein-2.13.1-bookworm` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:03f55c875dfcd16b3a8bb980b39abc46befd576a96473ceb75d1485ef3b24d33
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **229.6 MB (229634931 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:71853b41caacb080021458a24a270090602eddcf0849d9112dad31273e78edf5`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["repl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 03:23:54 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 19 Dec 2026 03:23:54 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 19 Dec 2026 03:23:54 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 03:23:54 GMT
ENV LEIN_VERSION=2.13.1
# Sat, 19 Dec 2026 03:23:54 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Sat, 19 Dec 2026 03:23:55 GMT
WORKDIR /tmp
# Sat, 19 Dec 2026 03:25:03 GMT
RUN set -eux; apt-get update && apt-get install -y make maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Sat, 19 Dec 2026 03:25:03 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Sat, 19 Dec 2026 03:25:03 GMT
ENV LEIN_ROOT=1
# Sat, 19 Dec 2026 03:25:04 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Sat, 19 Dec 2026 03:25:04 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Sat, 19 Dec 2026 03:25:04 GMT
ENTRYPOINT ["entrypoint"]
# Sat, 19 Dec 2026 03:25:04 GMT
CMD ["repl"]
```

-	Layers:
	-	`sha256:100f19ce285856fb5d4ea208918929481fc18e73f4b87af515524504594d85d7`  
		Last Modified: Sat, 19 Dec 2026 01:15:51 GMT  
		Size: 48.4 MB (48431337 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0a7069191132e5350ec346e8acb86285ab8840d7f5ebd9e23638d075eefc845d`  
		Last Modified: Sat, 19 Dec 2026 03:26:12 GMT  
		Size: 156.7 MB (156720639 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dfc6cd5f479ad60cbc18f0f3fd3312392075a97625ea1670e153596d01733f52`  
		Last Modified: Sat, 19 Dec 2026 03:26:09 GMT  
		Size: 20.0 MB (19966836 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:34595ac93b99e20c6b508f5dfd1236559b3e29b662d7f0ad8f8ff4d01e0bc102`  
		Last Modified: Sat, 19 Dec 2026 03:26:08 GMT  
		Size: 4.5 MB (4515190 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1b93a89a6f5394b0949158a15342e32724a26d183a6b1d825cc7b6e296c0b2ff`  
		Last Modified: Sat, 19 Dec 2026 03:26:08 GMT  
		Size: 897.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-21-lein-2.13.1-bookworm` - unknown; unknown

```console
$ docker pull clojure@sha256:89b629d9ecc7167f2632befa32f6df2e33fd155553b628c2e58f4b30a00fc997
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.3 MB (4340280 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:054eb47d49997c447079df23e81cef48f84cd98766cd01126539f0e270895cd3`

```dockerfile
```

-	Layers:
	-	`sha256:734a83a5fa09edb8c9df5f4dbb7b03c047c7b96063798db09c5e9a36bd96bae4`  
		Last Modified: Sat, 19 Dec 2026 03:26:08 GMT  
		Size: 4.3 MB (4321151 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9ea905dca2e762467f9463b28c1b04bf764591d36adb86fd28f006c032305151`  
		Last Modified: Sat, 19 Dec 2026 03:26:08 GMT  
		Size: 19.1 KB (19129 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-21-lein-2.13.1-bookworm` - linux; ppc64le

```console
$ docker pull clojure@sha256:301e2838fb714015d89cf548512c7d28645cda01a9fcad0a5ecb5b233b514797
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **234.8 MB (234835790 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3bbe584302f6730b0fec9c662fa5c427862d92b0ab405fa647ee5849eed6c0be`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["repl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 10:30:45 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 19 Dec 2026 10:30:45 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 19 Dec 2026 10:30:45 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 10:30:45 GMT
ENV LEIN_VERSION=2.13.1
# Sat, 19 Dec 2026 10:30:45 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Sat, 19 Dec 2026 10:30:45 GMT
WORKDIR /tmp
# Sat, 19 Dec 2026 10:33:03 GMT
RUN set -eux; apt-get update && apt-get install -y make maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Sat, 19 Dec 2026 10:33:03 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Sat, 19 Dec 2026 10:33:03 GMT
ENV LEIN_ROOT=1
# Sat, 19 Dec 2026 10:33:07 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Sat, 19 Dec 2026 10:33:07 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Sat, 19 Dec 2026 10:33:07 GMT
ENTRYPOINT ["entrypoint"]
# Sat, 19 Dec 2026 10:33:07 GMT
CMD ["repl"]
```

-	Layers:
	-	`sha256:3ca6c6372adfd8daad98d5b6cc189a99f9807303b30f3e05015b6e191c16b9ad`  
		Last Modified: Sat, 19 Dec 2026 01:15:23 GMT  
		Size: 52.4 MB (52366796 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7f5a718a1d08a4508d66b4fac3caf2f6cebb5d47609b19b52d5075f752ba4543`  
		Last Modified: Sat, 19 Dec 2026 10:34:21 GMT  
		Size: 157.6 MB (157596444 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e66a11da5a565648e996d37268e94be5e27c89bfc1053b2c399964116953d29f`  
		Last Modified: Sat, 19 Dec 2026 10:34:18 GMT  
		Size: 20.4 MB (20356407 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f8d51b806084465fa1bd9c78032a5ce891e4c3bf12fcc43614ace0499737cfd2`  
		Last Modified: Sat, 19 Dec 2026 10:34:18 GMT  
		Size: 4.5 MB (4515214 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c0e07aa602faa22fd460e2828c696de6622b7a081953194fc61d6dfab0d915b1`  
		Last Modified: Sat, 19 Dec 2026 10:34:17 GMT  
		Size: 897.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-21-lein-2.13.1-bookworm` - unknown; unknown

```console
$ docker pull clojure@sha256:ea2755c8e30f786780b8c6337fae49ce41a8028c6f40b164201d6d869daa61b8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.3 MB (4341359 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a245859d64d8fa501ed6f3ba3cc8fd6804944e200ea70d39e8be65c150769c6b`

```dockerfile
```

-	Layers:
	-	`sha256:bf312eca3d09a0dc69566cc17b9f0f634062d527967fe0af3f61acf02d6d1a22`  
		Last Modified: Sat, 19 Dec 2026 10:34:17 GMT  
		Size: 4.3 MB (4322319 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:37a75d74d963e4fd91debe8648e6cbd5256dfcaf4a7756f45b6ccd575a3da1e9`  
		Last Modified: Sat, 19 Dec 2026 10:34:17 GMT  
		Size: 19.0 KB (19040 bytes)  
		MIME: application/vnd.in-toto+json
