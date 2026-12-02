## `clojure:temurin-17-lein-2.13.1-bookworm-slim`

```console
$ docker pull clojure@sha256:883a9aa6064af3dd8a1e4ae038d30e4ee4e79ee85214c6ed5882d95f6fd1e0cd
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `clojure:temurin-17-lein-2.13.1-bookworm-slim` - linux; amd64

```console
$ docker pull clojure@sha256:3bf1d016795808403dfcc692cb9bb1c6fc522394026445ccfdebb8cabfadd93d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **197.0 MB (196963667 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6a559a6177a6b661732ed5224fdfc28c8561e0e180aa6977f8c4f030d0c6ad80`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1795392000'
# Wed, 02 Dec 2026 06:31:56 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 06:31:56 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Wed, 02 Dec 2026 06:31:56 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 06:31:56 GMT
ENV LEIN_VERSION=2.13.1
# Wed, 02 Dec 2026 06:31:56 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Wed, 02 Dec 2026 06:31:57 GMT
WORKDIR /tmp
# Wed, 02 Dec 2026 06:33:05 GMT
RUN set -eux; apt-get update && apt-get install -y maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Wed, 02 Dec 2026 06:33:05 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Wed, 02 Dec 2026 06:33:05 GMT
ENV LEIN_ROOT=1
# Wed, 02 Dec 2026 06:33:06 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Wed, 02 Dec 2026 06:33:07 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Wed, 02 Dec 2026 06:33:07 GMT
ENTRYPOINT ["entrypoint"]
# Wed, 02 Dec 2026 06:33:07 GMT
CMD ["repl"]
```

-	Layers:
	-	`sha256:b1dd3d113aab1041fd80cc61d9db7ffbc058f756bf46fc149a0d9aa8b85935f4`  
		Last Modified: Tue, 24 Nov 2026 03:39:57 GMT  
		Size: 28.2 MB (28247960 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b7ee8d1067405e86cb719ec69de5ab5da8bdda4d79b3b248d4b5f193b671b742`  
		Last Modified: Wed, 02 Dec 2026 06:33:27 GMT  
		Size: 146.1 MB (146114279 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f2e0f0754de5d49f77da128e18ec7dc4f4ffee3764f66ddfc1f5531e66fbffde`  
		Last Modified: Wed, 02 Dec 2026 06:33:24 GMT  
		Size: 18.1 MB (18085321 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f6339d4b62e0fcf9ddae9818d1e22408303d8137c96136ba47a9ad54653fbaa7`  
		Last Modified: Wed, 02 Dec 2026 06:33:23 GMT  
		Size: 4.5 MB (4515177 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7d9bcf328ec3231e3735e3e0a566718659a111cab1499add9e22e78463653070`  
		Last Modified: Wed, 02 Dec 2026 06:33:23 GMT  
		Size: 898.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-17-lein-2.13.1-bookworm-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:631c3bf56365e5420168da483bc98c91ada476f40cbd79e6b637f008a5ab4ed6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.8 MB (2754692 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d9b1baa8398b6f86ead4f10ea2861f72e7eef817ba697e3c6f2198985b1913dc`

```dockerfile
```

-	Layers:
	-	`sha256:47b080cbab9ca4dc8a0c191dc2e599fe7a3dd6d7be86962823f1477cc9d03e11`  
		Last Modified: Wed, 02 Dec 2026 06:33:23 GMT  
		Size: 2.7 MB (2736323 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2f85fab7d0693880c7d0b244e2c6a8656b56381ab2e75c830ad83dd4c43e8e13`  
		Last Modified: Wed, 02 Dec 2026 06:33:23 GMT  
		Size: 18.4 KB (18369 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-17-lein-2.13.1-bookworm-slim` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:7c7de06c6602bf97e3fb780b0e2db2c9d91ce10703b1e116cc0d3d1d7160571d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **195.6 MB (195570691 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d91f4fb1e05b231d6ca03bc9e795c1cfcd4b17b6ba24dad40f3b35d08209c96d`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1795392000'
# Wed, 02 Dec 2026 06:32:07 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 06:32:07 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Wed, 02 Dec 2026 06:32:07 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 06:32:07 GMT
ENV LEIN_VERSION=2.13.1
# Wed, 02 Dec 2026 06:32:07 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Wed, 02 Dec 2026 06:32:07 GMT
WORKDIR /tmp
# Wed, 02 Dec 2026 06:33:14 GMT
RUN set -eux; apt-get update && apt-get install -y maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Wed, 02 Dec 2026 06:33:14 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Wed, 02 Dec 2026 06:33:14 GMT
ENV LEIN_ROOT=1
# Wed, 02 Dec 2026 06:33:16 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Wed, 02 Dec 2026 06:33:16 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Wed, 02 Dec 2026 06:33:16 GMT
ENTRYPOINT ["entrypoint"]
# Wed, 02 Dec 2026 06:33:16 GMT
CMD ["repl"]
```

-	Layers:
	-	`sha256:7f1aa0b5c351d0542b2066749ed47608e5873bcdd1fd14f4df6f0a05cac02f8e`  
		Last Modified: Tue, 24 Nov 2026 03:40:09 GMT  
		Size: 28.1 MB (28144305 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b6b419e9693c2baa4821aa8150f82399704e4d1d59ab928e3be2681d17bbd298`  
		Last Modified: Wed, 02 Dec 2026 06:33:36 GMT  
		Size: 145.0 MB (144994561 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:80c7d5fae8229580c0531dc5321d1d2a8c8aacf43f1c7c39a3b4da4c1de00cdb`  
		Last Modified: Wed, 02 Dec 2026 06:33:33 GMT  
		Size: 17.9 MB (17915711 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6082f4e86fd16be5c15bddfa2a8faf5317a4edcdad17d2d8915ac4b7c8798056`  
		Last Modified: Wed, 02 Dec 2026 06:33:33 GMT  
		Size: 4.5 MB (4515184 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:88ecdb9861ce1b01a987a00421af9b5c70b3912f2b4d9fe7d1892bdcdbd69c2d`  
		Last Modified: Wed, 02 Dec 2026 06:33:32 GMT  
		Size: 898.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-17-lein-2.13.1-bookworm-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:1f0a70230a89f1fd1c5806e667a106de9c0264ac4aa6e2d509e474d4e47e9f22
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.8 MB (2754428 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8eb03dac4e0d0f17b2205af82688bb95e6dbb67b6c6d1d104eaf0292632d0515`

```dockerfile
```

-	Layers:
	-	`sha256:079573406ee13ff5e1058a897338fb7a2545ed0378407c43f4a0280bc26375d0`  
		Last Modified: Wed, 02 Dec 2026 06:33:32 GMT  
		Size: 2.7 MB (2735938 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:703f002c307a986c12941f664b1f18cc737f9090d071a0b680e906ba0a01ad81`  
		Last Modified: Wed, 02 Dec 2026 06:33:32 GMT  
		Size: 18.5 KB (18490 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-17-lein-2.13.1-bookworm-slim` - linux; ppc64le

```console
$ docker pull clojure@sha256:6c09fbab84a83737bd52c128a8bd9f133a0449e202d449df8e625fc238a580b2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **199.8 MB (199781394 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3dd616f178108bb884883228540898ce09fd68b54252959b45630029f7f151cb`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'bookworm' '@1795392000'
# Wed, 02 Dec 2026 08:05:53 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 08:05:53 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Wed, 02 Dec 2026 08:05:53 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 08:05:53 GMT
ENV LEIN_VERSION=2.13.1
# Wed, 02 Dec 2026 08:05:53 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Wed, 02 Dec 2026 08:05:53 GMT
WORKDIR /tmp
# Wed, 02 Dec 2026 08:08:11 GMT
RUN set -eux; apt-get update && apt-get install -y maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Wed, 02 Dec 2026 08:08:11 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Wed, 02 Dec 2026 08:08:11 GMT
ENV LEIN_ROOT=1
# Wed, 02 Dec 2026 08:08:15 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Wed, 02 Dec 2026 08:08:15 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Wed, 02 Dec 2026 08:08:15 GMT
ENTRYPOINT ["entrypoint"]
# Wed, 02 Dec 2026 08:08:15 GMT
CMD ["repl"]
```

-	Layers:
	-	`sha256:a6a60ee161e1a240cbcc7442cf284ad6d493b1dd2b14668095ddc44fbce029cc`  
		Last Modified: Tue, 24 Nov 2026 03:39:18 GMT  
		Size: 32.1 MB (32093504 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cdfc66d53e448c1b9783176c3267003d741c89c1235ff0fa6e07724eb3a0f8c8`  
		Last Modified: Wed, 02 Dec 2026 08:08:54 GMT  
		Size: 144.9 MB (144893073 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:796e7471a48461a7302cf95c0d48d6722a5afc8c31f84b4d79c90480c5f86872`  
		Last Modified: Wed, 02 Dec 2026 08:08:51 GMT  
		Size: 18.3 MB (18278693 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ba8f686948e85973326a98e4163d3cece45cd2b5da3c0fc0fb0ac22ba1153f82`  
		Last Modified: Wed, 02 Dec 2026 08:08:50 GMT  
		Size: 4.5 MB (4515194 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dd4cf02e2500b81541e5c2b6c044c570329e7c34b85ecec827e4022d4cc19648`  
		Last Modified: Wed, 02 Dec 2026 08:08:50 GMT  
		Size: 898.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-17-lein-2.13.1-bookworm-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:3893f042ac94005a9a08e728d98813a9e0093576d4660cee7625132e28ce507d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.8 MB (2755323 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:749815686a8aa719a78d9d6a70e8f703999385d068be7460f80c942f7aa3a53a`

```dockerfile
```

-	Layers:
	-	`sha256:bbf5ca7fd763e32e2eb6f50d83ac9a64c4a1881b20280a09f2635f5590d4243c`  
		Last Modified: Wed, 02 Dec 2026 08:08:50 GMT  
		Size: 2.7 MB (2736910 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ba9365253e61bbe9ab2d08cbb5b011eae42c9440bf91a96b8f430da8368ab17b`  
		Last Modified: Wed, 02 Dec 2026 08:08:50 GMT  
		Size: 18.4 KB (18413 bytes)  
		MIME: application/vnd.in-toto+json
