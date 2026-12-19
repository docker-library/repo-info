## `clojure:temurin-17-lein-2.13.1-trixie-slim`

```console
$ docker pull clojure@sha256:18ab1138d1427b721455ef5d319913d6330a4a77aa9a55753185912a44c4d2e6
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `clojure:temurin-17-lein-2.13.1-trixie-slim` - linux; amd64

```console
$ docker pull clojure@sha256:6aeb90e332e6a23d1030ede7c17497e540cbe04171f107d44466ad77b4918956
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **197.3 MB (197304835 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f9121957d9cdaf9a763406a8c00ca9f4b390d8a166ac58d153f146ff400a494f`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["repl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 03:14:34 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 19 Dec 2026 03:14:34 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 19 Dec 2026 03:14:34 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 03:14:34 GMT
ENV LEIN_VERSION=2.13.1
# Sat, 19 Dec 2026 03:14:34 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Sat, 19 Dec 2026 03:14:34 GMT
WORKDIR /tmp
# Sat, 19 Dec 2026 03:15:42 GMT
RUN set -eux; apt-get update && apt-get install -y maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Sat, 19 Dec 2026 03:15:42 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Sat, 19 Dec 2026 03:15:42 GMT
ENV LEIN_ROOT=1
# Sat, 19 Dec 2026 03:15:44 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Sat, 19 Dec 2026 03:15:44 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Sat, 19 Dec 2026 03:15:44 GMT
ENTRYPOINT ["entrypoint"]
# Sat, 19 Dec 2026 03:15:44 GMT
CMD ["repl"]
```

-	Layers:
	-	`sha256:95e67d9a68c49a4851abf3fb57c4ce47e2062edebb16dd0a4bd711b40f37a13b`  
		Last Modified: Sat, 19 Dec 2026 01:16:39 GMT  
		Size: 29.9 MB (29929815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:34798b7da9e7b521ff98840f8db42b1aead1b6de0ec72d21220e12038865a3ee`  
		Last Modified: Sat, 19 Dec 2026 03:16:32 GMT  
		Size: 146.1 MB (146114254 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fec4358093e95046aa4ca17ac6d232648216504daf10f0d1289021c7b90dd4ec`  
		Last Modified: Sat, 19 Dec 2026 03:16:28 GMT  
		Size: 16.7 MB (16744617 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:72c8d18ccde781753c19d3d28192598443aac08b1c22abc2b57534e26783a088`  
		Last Modified: Sat, 19 Dec 2026 03:16:28 GMT  
		Size: 4.5 MB (4515221 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ff9b215efa172b56202ad5d25b5b5fb555511ad6f98082b46e6133d08e59b4be`  
		Last Modified: Sat, 19 Dec 2026 03:16:28 GMT  
		Size: 896.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-17-lein-2.13.1-trixie-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:b119ef4189fbde68764f80faaa30a954e5ef4136d495adc6dbc34eef1bbb1d2f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.4 MB (2422650 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:54e07ce8b9d338ed1f21dc8b014012bf77b45cce8f47465f33b4168b39596853`

```dockerfile
```

-	Layers:
	-	`sha256:a21f159274cc6b28aef497ee52742352de744a76a0973d0a016ef0c9fe37b6ff`  
		Last Modified: Sat, 19 Dec 2026 03:16:28 GMT  
		Size: 2.4 MB (2404302 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6dbb5a80b0176341744503d2e772094e121290ed24b100a6b28bfa65cd4a97d3`  
		Last Modified: Sat, 19 Dec 2026 03:16:28 GMT  
		Size: 18.3 KB (18348 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-17-lein-2.13.1-trixie-slim` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:4a9632f51e79272a9a2d2c813dab6e0df34da631fc353dbd90b57c23c7376c3d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **196.5 MB (196507067 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d25cb9baca0ced29861cb934c840e62a935f1793fcd8978039be9ba2b5a85bde`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["repl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 03:23:21 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 19 Dec 2026 03:23:21 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 19 Dec 2026 03:23:21 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 03:23:21 GMT
ENV LEIN_VERSION=2.13.1
# Sat, 19 Dec 2026 03:23:21 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Sat, 19 Dec 2026 03:23:21 GMT
WORKDIR /tmp
# Sat, 19 Dec 2026 03:24:36 GMT
RUN set -eux; apt-get update && apt-get install -y maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Sat, 19 Dec 2026 03:24:36 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Sat, 19 Dec 2026 03:24:36 GMT
ENV LEIN_ROOT=1
# Sat, 19 Dec 2026 03:24:38 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Sat, 19 Dec 2026 03:24:38 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Sat, 19 Dec 2026 03:24:38 GMT
ENTRYPOINT ["entrypoint"]
# Sat, 19 Dec 2026 03:24:38 GMT
CMD ["repl"]
```

-	Layers:
	-	`sha256:9ecb652be573c707bd41b8b97f2597c2edd52a5ca421b966f5c8fc8a118ba6ed`  
		Last Modified: Sat, 19 Dec 2026 01:16:50 GMT  
		Size: 30.3 MB (30284291 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:345b8e807facf37df96dfa64e0058dcae44534a3346ffe98d5c798b371576dc2`  
		Last Modified: Sat, 19 Dec 2026 03:25:27 GMT  
		Size: 145.0 MB (144994589 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b9c1f47b072d00be02fd44f23c3defcfbe59587d5fdab85e09d6fe0746ece19c`  
		Last Modified: Sat, 19 Dec 2026 03:25:24 GMT  
		Size: 16.7 MB (16712037 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c0c6edc465897b51327967f0f97d50f94a325de4e7aea5a29b644702524b3def`  
		Last Modified: Sat, 19 Dec 2026 03:25:24 GMT  
		Size: 4.5 MB (4515221 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ad05eef6dfbbd30bf2916ca4a16ae1d0c606064ec47eddd5cfbbdb8c5411c17f`  
		Last Modified: Sat, 19 Dec 2026 03:25:23 GMT  
		Size: 897.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-17-lein-2.13.1-trixie-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:69c26592f8125d39161431e43dd4f851f82fddd8dbc44ed4e2b787026cdf7707
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.4 MB (2422410 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ac7f1fa47f3ccd520da5613efb8814694b2812e1b8b558bdc56be12866cbd89b`

```dockerfile
```

-	Layers:
	-	`sha256:adcb6b88e64d02d13908b05ab6c601924b0879046e5fe6ae4fd92cddbbad01d6`  
		Last Modified: Sat, 19 Dec 2026 03:25:24 GMT  
		Size: 2.4 MB (2403940 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:30b097e419c1a538be23dfc04e85ac5b1524cf56f9bbb5ec3a5cfa7c2d4488c6`  
		Last Modified: Sat, 19 Dec 2026 03:25:23 GMT  
		Size: 18.5 KB (18470 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-17-lein-2.13.1-trixie-slim` - linux; ppc64le

```console
$ docker pull clojure@sha256:e56adc4e466de31a7390ca6b9870911558d97d42d86fe0001ca2ee19f39f6c45
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **199.9 MB (199929845 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:56163f90180723823ab2fc38cfb7dcbdf99bd9222be4fc6ad56960620664dea7`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["repl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 10:23:26 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 19 Dec 2026 10:23:26 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 19 Dec 2026 10:23:26 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 10:23:26 GMT
ENV LEIN_VERSION=2.13.1
# Sat, 19 Dec 2026 10:23:26 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Sat, 19 Dec 2026 10:23:26 GMT
WORKDIR /tmp
# Sat, 19 Dec 2026 10:25:56 GMT
RUN set -eux; apt-get update && apt-get install -y maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Sat, 19 Dec 2026 10:25:56 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Sat, 19 Dec 2026 10:25:56 GMT
ENV LEIN_ROOT=1
# Sat, 19 Dec 2026 10:26:00 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Sat, 19 Dec 2026 10:26:01 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Sat, 19 Dec 2026 10:26:01 GMT
ENTRYPOINT ["entrypoint"]
# Sat, 19 Dec 2026 10:26:01 GMT
CMD ["repl"]
```

-	Layers:
	-	`sha256:a00ffc9f1441bd3e97b65fb4fe3c14a6963af981adf5b5b920791a131eb2384a`  
		Last Modified: Sat, 19 Dec 2026 01:18:24 GMT  
		Size: 33.7 MB (33738339 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c7c6d91b3bb31e9f9856af580f3ff6b923dbb8d45e174849f944d54863e88f86`  
		Last Modified: Sat, 19 Dec 2026 10:27:31 GMT  
		Size: 144.9 MB (144893028 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:43ec81e7992f7ae604404073f09affd7ffdce63ecd91facda0323b4adf3dc782`  
		Last Modified: Sat, 19 Dec 2026 10:27:28 GMT  
		Size: 16.8 MB (16782350 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:074bc8e5e130c87b3250ab6407f9be57eaf2cf53f320475c4a14939edfaa1f93`  
		Last Modified: Sat, 19 Dec 2026 10:27:27 GMT  
		Size: 4.5 MB (4515199 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4058c1c98514c3cfa93ab9b4c3d4182638a31728177a3bb0553b163d17ec678f`  
		Last Modified: Sat, 19 Dec 2026 10:27:27 GMT  
		Size: 897.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-17-lein-2.13.1-trixie-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:2c1d6736cbe1d1efec6ff989ce86370cd4e76ecc83ec92d1ce12fc454bf78eb6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.4 MB (2422595 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:45309055ca4da3b9986143b8a063fd9044c876f86d425aa42c9c77fb938d9148`

```dockerfile
```

-	Layers:
	-	`sha256:ecdb2e769f3170ee389173fd1ee12c4dcb39c3c830b481638c3842042b83d3d9`  
		Last Modified: Sat, 19 Dec 2026 10:27:27 GMT  
		Size: 2.4 MB (2404202 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8cda39641662518f715e5351daac38cf80747073ba1ab082f5db3c264f6a1bf9`  
		Last Modified: Sat, 19 Dec 2026 10:27:27 GMT  
		Size: 18.4 KB (18393 bytes)  
		MIME: application/vnd.in-toto+json
