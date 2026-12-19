## `clojure:temurin-25-lein-2.13.1-bookworm-slim`

```console
$ docker pull clojure@sha256:4ae9cc6f63664bd463d2cab5ff8d75679d9519e0ffe88288a2c32e0bc169c2c4
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `clojure:temurin-25-lein-2.13.1-bookworm-slim` - linux; amd64

```console
$ docker pull clojure@sha256:9b2db621abca819177598d4f540bb3287872732d1f3c93777342460adf946152
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **143.5 MB (143455908 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1c99ed30021364e86319d6b81a8a1fa6f2635fb0b1e8594b92a9a8f05cb09895`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["repl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 03:16:55 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 19 Dec 2026 03:16:55 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 19 Dec 2026 03:16:55 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 03:16:55 GMT
ENV LEIN_VERSION=2.13.1
# Sat, 19 Dec 2026 03:16:55 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Sat, 19 Dec 2026 03:16:55 GMT
WORKDIR /tmp
# Sat, 19 Dec 2026 03:17:58 GMT
RUN set -eux; apt-get update && apt-get install -y maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Sat, 19 Dec 2026 03:17:58 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Sat, 19 Dec 2026 03:17:58 GMT
ENV LEIN_ROOT=1
# Sat, 19 Dec 2026 03:17:59 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Sat, 19 Dec 2026 03:17:59 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Sat, 19 Dec 2026 03:17:59 GMT
ENTRYPOINT ["entrypoint"]
# Sat, 19 Dec 2026 03:17:59 GMT
CMD ["repl"]
```

-	Layers:
	-	`sha256:4f533ded413922a274cb1da49863b31e97ccade8007d1238b7644a7534bc3200`  
		Last Modified: Sat, 19 Dec 2026 01:16:14 GMT  
		Size: 28.3 MB (28253783 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:95209d768cc845a985c3a05991499b2d29302ca2bef5c44c0378f912564ff45e`  
		Last Modified: Sat, 19 Dec 2026 03:18:46 GMT  
		Size: 92.6 MB (92613939 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8c7b239b62560d44b86b04a82a87d5243f2d8950886586ee93c9c3f65549680b`  
		Last Modified: Sat, 19 Dec 2026 03:18:44 GMT  
		Size: 18.1 MB (18072077 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2b117db77f250beed17ca3de53e5fc55d5abfa25351bfafcf00a487e85f5428d`  
		Last Modified: Sat, 19 Dec 2026 03:18:43 GMT  
		Size: 4.5 MB (4515180 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dae92876782f862e1fea2f8db60348532d09756b5ee4b8230644d409956af3fd`  
		Last Modified: Sat, 19 Dec 2026 03:18:43 GMT  
		Size: 897.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-25-lein-2.13.1-bookworm-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:eafdb1ba370edea2ba1f40a4d4b7b36709ee3d4043155a67c7ce9665940aea8f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.8 MB (2754671 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b8be0cc849018723a160b32447d51b6e8825a7be9da238589c849846160179ee`

```dockerfile
```

-	Layers:
	-	`sha256:0494eea4e578f4a129bddca448b2f207e3311b1ec48e298e50b9419e1e9bf787`  
		Last Modified: Sat, 19 Dec 2026 03:18:43 GMT  
		Size: 2.7 MB (2735647 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5ca99159a6c0e5f5d9d921caf19b023e8050c75d41e400d03007d12823d621de`  
		Last Modified: Sat, 19 Dec 2026 03:18:43 GMT  
		Size: 19.0 KB (19024 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-25-lein-2.13.1-bookworm-slim` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:d8bb84849cd45e69e69def4ffadc6b1f41a8afad29a0be549a3283f231153cc4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **142.1 MB (142130543 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:518863a33936ddf05fb440a4a33bfc0e3d83e5141f7be09be5f8ea7243439ff7`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["repl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 03:26:29 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 19 Dec 2026 03:26:29 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 19 Dec 2026 03:26:29 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 03:26:29 GMT
ENV LEIN_VERSION=2.13.1
# Sat, 19 Dec 2026 03:26:29 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Sat, 19 Dec 2026 03:26:29 GMT
WORKDIR /tmp
# Sat, 19 Dec 2026 03:27:38 GMT
RUN set -eux; apt-get update && apt-get install -y maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Sat, 19 Dec 2026 03:27:38 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Sat, 19 Dec 2026 03:27:38 GMT
ENV LEIN_ROOT=1
# Sat, 19 Dec 2026 03:27:40 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Sat, 19 Dec 2026 03:27:40 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Sat, 19 Dec 2026 03:27:40 GMT
ENTRYPOINT ["entrypoint"]
# Sat, 19 Dec 2026 03:27:40 GMT
CMD ["repl"]
```

-	Layers:
	-	`sha256:e8aec582d9747d2837a39db4c7b4a443b1e28562159b1ad600f6237f25b83900`  
		Last Modified: Sat, 19 Dec 2026 01:15:56 GMT  
		Size: 28.2 MB (28154115 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e64eef7f8559bd295ba54e2d90473e1eefcc1f9f8747274ed39a25aaad48c343`  
		Last Modified: Sat, 19 Dec 2026 03:28:27 GMT  
		Size: 91.6 MB (91553896 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ea7c3443f029248427f93d2d39f090155d90530bafbc255b4504087df2cd9645`  
		Last Modified: Sat, 19 Dec 2026 03:28:25 GMT  
		Size: 17.9 MB (17906395 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c2935e5585cd9a13c0829e20a4ceea7b21ec961bd32aebce16e9aa25837094a0`  
		Last Modified: Sat, 19 Dec 2026 03:28:25 GMT  
		Size: 4.5 MB (4515208 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fb047200b8431eae0f388e7b0fffb04335a1b49d7a444497889f1c24b79fed70`  
		Last Modified: Sat, 19 Dec 2026 03:28:24 GMT  
		Size: 897.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-25-lein-2.13.1-bookworm-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:9f568fcbc8b0b926dacbc1874fa67b63f7690f57261a76024b03f0a50fe15ca4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.8 MB (2754452 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:eaff06894003b8017ba7e048deb4092757d3ed23ce7d3fd1b975d474b4ec928c`

```dockerfile
```

-	Layers:
	-	`sha256:c29e2471d5f21954daad924de1c2a70d20763203af4b1f8a7350a47fd834eb1f`  
		Last Modified: Sat, 19 Dec 2026 03:28:25 GMT  
		Size: 2.7 MB (2735283 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4457db625c61f3ead6c025ffed7b73840ea97d1c5e8ec93e67f88dc667153763`  
		Last Modified: Sat, 19 Dec 2026 03:28:25 GMT  
		Size: 19.2 KB (19169 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-25-lein-2.13.1-bookworm-slim` - linux; ppc64le

```console
$ docker pull clojure@sha256:e6f13e6d471e6b41ef5575ef2fd4898dac3e75ea675815be09dd82a97876f9ec
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **145.0 MB (145008763 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0b9595fcfcfad77d1042e16de0549b8283cc4a88d395577bda1b7c3726ae7f33`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'bookworm' '@1795392000'
# Wed, 02 Dec 2026 08:22:21 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 08:22:21 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Wed, 02 Dec 2026 08:22:21 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 08:22:21 GMT
ENV LEIN_VERSION=2.13.1
# Wed, 02 Dec 2026 08:22:21 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Wed, 02 Dec 2026 08:22:22 GMT
WORKDIR /tmp
# Wed, 02 Dec 2026 08:24:55 GMT
RUN set -eux; apt-get update && apt-get install -y maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Wed, 02 Dec 2026 08:24:55 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Wed, 02 Dec 2026 08:24:55 GMT
ENV LEIN_ROOT=1
# Wed, 02 Dec 2026 08:25:00 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Wed, 02 Dec 2026 08:25:01 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Wed, 02 Dec 2026 08:25:01 GMT
ENTRYPOINT ["entrypoint"]
# Wed, 02 Dec 2026 08:25:01 GMT
CMD ["repl"]
```

-	Layers:
	-	`sha256:a6a60ee161e1a240cbcc7442cf284ad6d493b1dd2b14668095ddc44fbce029cc`  
		Last Modified: Tue, 24 Nov 2026 03:39:18 GMT  
		Size: 32.1 MB (32093504 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:780246dd615b71be4a07075ee9dc64ffb6beb7f62e77135a2254adc63eac4740`  
		Last Modified: Wed, 02 Dec 2026 08:25:37 GMT  
		Size: 90.1 MB (90119605 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:04fccc76c6bfd67e4890b0c8195603ad769a8f6633c0bcb3ea27295999e167ef`  
		Last Modified: Wed, 02 Dec 2026 08:25:35 GMT  
		Size: 18.3 MB (18279502 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7a2c2a539e25b941d7a437a85a0e82f885064de40d940e3dc3d333323a25a478`  
		Last Modified: Wed, 02 Dec 2026 08:25:35 GMT  
		Size: 4.5 MB (4515224 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c263a2cef4c93a40f56d87056c5c9c7720e3c33b96e1622794bc63f8d36580a1`  
		Last Modified: Wed, 02 Dec 2026 08:25:34 GMT  
		Size: 896.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-25-lein-2.13.1-bookworm-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:1dab36e99a0398fcfd19c1250751e948d397ec5194f98eee1bab53c71c2a2b44
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.7 MB (2706754 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:15c5e7c1306c07c94e220d22c271a2896d786653d085f2799958deaff53a97db`

```dockerfile
```

-	Layers:
	-	`sha256:fde383a9e90e3d4939b6a85a03f72d69d7806a42f96d9e6503cf41c26f2d4dc0`  
		Last Modified: Wed, 02 Dec 2026 08:25:35 GMT  
		Size: 2.7 MB (2687677 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f0fccf1d6965f1e2b029c36f5ce320ef6bc4c3899c61d605c637857e96842747`  
		Last Modified: Wed, 02 Dec 2026 08:25:34 GMT  
		Size: 19.1 KB (19077 bytes)  
		MIME: application/vnd.in-toto+json
