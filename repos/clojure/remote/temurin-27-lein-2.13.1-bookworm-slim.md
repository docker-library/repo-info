## `clojure:temurin-27-lein-2.13.1-bookworm-slim`

```console
$ docker pull clojure@sha256:7b7ddd62c7dd5d92ba71c17bd437a8ee65f2174c47d2fa56741772aa45488097
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `clojure:temurin-27-lein-2.13.1-bookworm-slim` - linux; amd64

```console
$ docker pull clojure@sha256:27ba94cc5d8e263d9184faadfc0ab6f44739f68e50e1a7a0a8a0bae1f17d5bd3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **144.5 MB (144491624 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b502fa3efdb8f5e5867d2de5c7c604145bcd52a7ba74366931508756104e72fe`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["repl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 03:18:38 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 19 Dec 2026 03:18:38 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 19 Dec 2026 03:18:38 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 03:18:38 GMT
ENV LEIN_VERSION=2.13.1
# Sat, 19 Dec 2026 03:18:38 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Sat, 19 Dec 2026 03:18:38 GMT
WORKDIR /tmp
# Sat, 19 Dec 2026 03:19:44 GMT
RUN set -eux; apt-get update && apt-get install -y maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Sat, 19 Dec 2026 03:19:44 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Sat, 19 Dec 2026 03:19:44 GMT
ENV LEIN_ROOT=1
# Sat, 19 Dec 2026 03:19:45 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Sat, 19 Dec 2026 03:19:45 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Sat, 19 Dec 2026 03:19:45 GMT
ENTRYPOINT ["entrypoint"]
# Sat, 19 Dec 2026 03:19:45 GMT
CMD ["repl"]
```

-	Layers:
	-	`sha256:4f533ded413922a274cb1da49863b31e97ccade8007d1238b7644a7534bc3200`  
		Last Modified: Sat, 19 Dec 2026 01:16:14 GMT  
		Size: 28.3 MB (28253783 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:023b14d490a06cfdfbabd751ef037df3d973cd7550615ca4cb41429c4d869b0f`  
		Last Modified: Sat, 19 Dec 2026 03:20:31 GMT  
		Size: 93.6 MB (93649718 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:07b9faca92db855271cf28d1e0d0c0d2b34841e54e3104c2b2939e81ae46eb90`  
		Last Modified: Sat, 19 Dec 2026 03:20:30 GMT  
		Size: 18.1 MB (18071985 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e2fccabbcc8befd511e376004c59e441c0195f2e3c7f3dd6cde4e168c6cbc914`  
		Last Modified: Sat, 19 Dec 2026 03:20:29 GMT  
		Size: 4.5 MB (4515208 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:792f9e6260ce4fd9700a2778a265d2680aabb0e14160c1e644bf171063918bda`  
		Last Modified: Sat, 19 Dec 2026 03:20:29 GMT  
		Size: 898.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-27-lein-2.13.1-bookworm-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:6451c3a15adc6c6e55ec6cf54c08d578635b6486733faf1640467c2053fcf656
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.7 MB (2749597 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b93a049be9892a9be38a9e640f4d427b8ffa80083b8e8f6699836483d305a837`

```dockerfile
```

-	Layers:
	-	`sha256:26f3eb7237c1be1139cbc575a219262166c5cf8fca70514c98c23df731d970f8`  
		Last Modified: Sat, 19 Dec 2026 03:20:29 GMT  
		Size: 2.7 MB (2731235 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:58db5844bcaf38537b3fec2e74b3f0aefd1eaf1c3a60ed67a043bea6aafa5010`  
		Last Modified: Sat, 19 Dec 2026 03:20:29 GMT  
		Size: 18.4 KB (18362 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-27-lein-2.13.1-bookworm-slim` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:992ba8e769a85b65c4abcae7bbde4f0d10e169f671bfa9f3568a962ebc856060
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **143.2 MB (143239721 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:dabcd36c02694427b60d30f80cba13d68c29af16edcd46b4dc102e65e1f94d62`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["repl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 03:27:54 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 19 Dec 2026 03:27:54 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 19 Dec 2026 03:27:54 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 03:27:54 GMT
ENV LEIN_VERSION=2.13.1
# Sat, 19 Dec 2026 03:27:54 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Sat, 19 Dec 2026 03:27:54 GMT
WORKDIR /tmp
# Sat, 19 Dec 2026 03:29:01 GMT
RUN set -eux; apt-get update && apt-get install -y maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Sat, 19 Dec 2026 03:29:01 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Sat, 19 Dec 2026 03:29:01 GMT
ENV LEIN_ROOT=1
# Sat, 19 Dec 2026 03:29:03 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Sat, 19 Dec 2026 03:29:03 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Sat, 19 Dec 2026 03:29:03 GMT
ENTRYPOINT ["entrypoint"]
# Sat, 19 Dec 2026 03:29:03 GMT
CMD ["repl"]
```

-	Layers:
	-	`sha256:e8aec582d9747d2837a39db4c7b4a443b1e28562159b1ad600f6237f25b83900`  
		Last Modified: Sat, 19 Dec 2026 01:15:56 GMT  
		Size: 28.2 MB (28154115 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cfa39069363f9f025dc2d045bc36e639ad4a3e1af37efc244fd01398ea60e403`  
		Last Modified: Sat, 19 Dec 2026 03:29:49 GMT  
		Size: 92.7 MB (92662945 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:212b751332d31a0fe66a8e27a85545aeeb20791f41d7b235e315cc47b1f6cd34`  
		Last Modified: Sat, 19 Dec 2026 03:29:48 GMT  
		Size: 17.9 MB (17906515 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d4135356e229824bbdc03df0fe6946bbb1fc9e5df6bba43b8d39f3b6a2b08a44`  
		Last Modified: Sat, 19 Dec 2026 03:29:47 GMT  
		Size: 4.5 MB (4515217 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:234cc70aca3bc70ceff8b63b0b5c5b341a6fbe245f80deed75ab54e103f2ec6b`  
		Last Modified: Sat, 19 Dec 2026 03:29:47 GMT  
		Size: 897.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-27-lein-2.13.1-bookworm-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:7f431523a85a79e8118a594cdccd4574fbf80e623d92d6c09a6c750922242d58
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.7 MB (2749330 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2919abab8e3eb593b499984151a8e28d63da99714f36cb90e433dd278c2eed9b`

```dockerfile
```

-	Layers:
	-	`sha256:d8e48f389b866b8b74831757dede7500a34b0543cc8d6faec2f2f468b643a5c0`  
		Last Modified: Sat, 19 Dec 2026 03:29:47 GMT  
		Size: 2.7 MB (2730847 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0d10e90e7cca20bbde8106d6144f9c6612c5d47525dd85ecb8551f42a89fecdc`  
		Last Modified: Sat, 19 Dec 2026 03:29:47 GMT  
		Size: 18.5 KB (18483 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-27-lein-2.13.1-bookworm-slim` - linux; ppc64le

```console
$ docker pull clojure@sha256:29be8045b77dd376b623e676de0353ae0c3dc8df258f3a8f40254bbee7bac4ba
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **146.8 MB (146816032 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7ba50cb9731357ec4be71c1e2de71239fd16ff815e46777589fdde29da1b4eb1`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["repl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 10:57:58 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 19 Dec 2026 10:57:58 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 19 Dec 2026 10:57:58 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 10:57:58 GMT
ENV LEIN_VERSION=2.13.1
# Sat, 19 Dec 2026 10:57:58 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Sat, 19 Dec 2026 10:57:58 GMT
WORKDIR /tmp
# Sat, 19 Dec 2026 11:00:38 GMT
RUN set -eux; apt-get update && apt-get install -y maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Sat, 19 Dec 2026 11:00:38 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Sat, 19 Dec 2026 11:00:38 GMT
ENV LEIN_ROOT=1
# Sat, 19 Dec 2026 11:00:43 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Sat, 19 Dec 2026 11:00:43 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Sat, 19 Dec 2026 11:00:43 GMT
ENTRYPOINT ["entrypoint"]
# Sat, 19 Dec 2026 11:00:43 GMT
CMD ["repl"]
```

-	Layers:
	-	`sha256:fbd221c38139283867b43213e565333d03e80e13ea06e98d50f7efdac0381ae6`  
		Last Modified: Sat, 19 Dec 2026 01:15:22 GMT  
		Size: 32.1 MB (32087386 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0c27667116e54eb59260206c15082f1a86b8a551f6c4e54597a4eefb4400c1fb`  
		Last Modified: Sat, 19 Dec 2026 11:02:28 GMT  
		Size: 91.9 MB (91933340 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:667d379dab616615ce03d9310f9600bc5cd79f3db68fd8c9f89be9eb99e920d2`  
		Last Modified: Sat, 19 Dec 2026 11:02:26 GMT  
		Size: 18.3 MB (18279205 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bda411c70a540576133abc5e397cccc7dee4267bf16ebabbf7e83a909d4ff2e2`  
		Last Modified: Sat, 19 Dec 2026 11:02:25 GMT  
		Size: 4.5 MB (4515174 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:115dc9f8126d00d62d385f8597dc15ae3e2956dd806cd6f760ec2d398e0fefc5`  
		Last Modified: Sat, 19 Dec 2026 11:02:25 GMT  
		Size: 895.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-27-lein-2.13.1-bookworm-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:e929959e302f47af0a9474ba3364444b859f5a33a2750003300aab08b742ab0f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.7 MB (2733727 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2c1b88cebe2e6cdf4af6299655e5289710e092ce6089d050b74ae9e1e8830916`

```dockerfile
```

-	Layers:
	-	`sha256:0d121d89c3366606cf63598bcd62900004910239dcd9176fe1c03aca5cd46c58`  
		Last Modified: Sat, 19 Dec 2026 11:02:25 GMT  
		Size: 2.7 MB (2715321 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:45e24c1f4c07dc85e09b9192f60182dda6bf4d4f66ff28513dec09848f863749`  
		Last Modified: Sat, 19 Dec 2026 11:02:25 GMT  
		Size: 18.4 KB (18406 bytes)  
		MIME: application/vnd.in-toto+json
