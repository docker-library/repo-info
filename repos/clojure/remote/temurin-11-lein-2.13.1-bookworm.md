## `clojure:temurin-11-lein-2.13.1-bookworm`

```console
$ docker pull clojure@sha256:bd31b97fcbb7032da5e4efaab420fe784044d47610207683b43ad43f43408e6d
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `clojure:temurin-11-lein-2.13.1-bookworm` - linux; amd64

```console
$ docker pull clojure@sha256:96c28d2b033dd85ad6b90e3bc06084f917253802533de8b524c95a8903029f37
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **219.1 MB (219127233 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:79a31398e484ce73533644cc1d4037763c9ad1efdff314f87903ef3a8a1b1f1c`
-	Default Command: `["lein","repl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 03:12:18 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 19 Dec 2026 03:12:18 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 19 Dec 2026 03:12:18 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 03:12:18 GMT
ENV LEIN_VERSION=2.13.1
# Sat, 19 Dec 2026 03:12:18 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Sat, 19 Dec 2026 03:12:18 GMT
WORKDIR /tmp
# Sat, 19 Dec 2026 03:13:21 GMT
RUN set -eux; apt-get update && apt-get install -y make maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Sat, 19 Dec 2026 03:13:21 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Sat, 19 Dec 2026 03:13:21 GMT
ENV LEIN_ROOT=1
# Sat, 19 Dec 2026 03:13:23 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Sat, 19 Dec 2026 03:13:23 GMT
CMD ["lein" "repl"]
```

-	Layers:
	-	`sha256:7a0f09ed50fc45b7720dfd8e71b473402e44de0efabdc9f035e153a488a19033`  
		Last Modified: Sat, 19 Dec 2026 01:15:57 GMT  
		Size: 48.5 MB (48533776 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b886ba9ad743c1e6f5254920d33eb11105130b88652c1a8122a0bc92a45a74ee`  
		Last Modified: Sat, 19 Dec 2026 03:14:12 GMT  
		Size: 145.9 MB (145945779 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3b0d477f840c77913b15c51d46b8922584538a58f33c581df592e8afd849cdf1`  
		Last Modified: Sat, 19 Dec 2026 03:14:10 GMT  
		Size: 20.1 MB (20132447 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c4e271008c49d4e490303d48519c64f6e07209bd87234d6a0c1ee31edc8a0cdd`  
		Last Modified: Sat, 19 Dec 2026 03:14:09 GMT  
		Size: 4.5 MB (4515199 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-11-lein-2.13.1-bookworm` - unknown; unknown

```console
$ docker pull clojure@sha256:4a76337bce7c2789ca2fec2deba5548c94243fc5204baa71fd9c24f1fa7f2c9d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.4 MB (4354870 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1f8468d535a4f0f4b360d309d245625bf8e0e1d70d2a05cdaaa88a6f3cedb266`

```dockerfile
```

-	Layers:
	-	`sha256:e35719d625bc0e878c0387afc1493f2bee3247e6b5c32df87e4ccfb55be2a69d`  
		Last Modified: Sat, 19 Dec 2026 03:14:09 GMT  
		Size: 4.3 MB (4338526 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8a49481bdf79c0dbbc3dff22802337cb66582b316879f2706b81ca1d22666e7c`  
		Last Modified: Sat, 19 Dec 2026 03:14:09 GMT  
		Size: 16.3 KB (16344 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-11-lein-2.13.1-bookworm` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:614bda4d9d94116771ba25ed6683e5c1ea306975a01bb3a29ec103bb28c5c1ea
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **215.6 MB (215577636 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:94cf9d5e15f88869aa01a75d46533bb1253046d8a866b4a28fa369c09bc2521b`
-	Default Command: `["lein","repl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 03:20:57 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 19 Dec 2026 03:20:57 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 19 Dec 2026 03:20:57 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 03:20:57 GMT
ENV LEIN_VERSION=2.13.1
# Sat, 19 Dec 2026 03:20:57 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Sat, 19 Dec 2026 03:20:57 GMT
WORKDIR /tmp
# Sat, 19 Dec 2026 03:22:04 GMT
RUN set -eux; apt-get update && apt-get install -y make maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Sat, 19 Dec 2026 03:22:04 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Sat, 19 Dec 2026 03:22:04 GMT
ENV LEIN_ROOT=1
# Sat, 19 Dec 2026 03:22:07 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Sat, 19 Dec 2026 03:22:07 GMT
CMD ["lein" "repl"]
```

-	Layers:
	-	`sha256:100f19ce285856fb5d4ea208918929481fc18e73f4b87af515524504594d85d7`  
		Last Modified: Sat, 19 Dec 2026 01:15:51 GMT  
		Size: 48.4 MB (48431337 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2b6010fa2c020dc9aa1bb50fc9ed9d2c6bd304ac6c62b9b88e8e911738a1afc3`  
		Last Modified: Sat, 19 Dec 2026 03:22:54 GMT  
		Size: 142.7 MB (142664205 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a3d8aa75bb297f1aaa736a2cb95c9050c3018caa4a7e8e89d2a3bdd61d8b9b6d`  
		Last Modified: Sat, 19 Dec 2026 03:22:51 GMT  
		Size: 20.0 MB (19966835 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ceed1bf612c03e444e27b699d1716058bb1e8b67402a9fc19302dde8ea529a38`  
		Last Modified: Sat, 19 Dec 2026 03:22:51 GMT  
		Size: 4.5 MB (4515227 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-11-lein-2.13.1-bookworm` - unknown; unknown

```console
$ docker pull clojure@sha256:c579d91a8d2156f5a3aef3702ae3efe4016781c48a8730ad48b4618a6eeaa36e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.4 MB (4355224 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cfb82d82f24c499e6535a5d886a745c7ba088c5d2ebe1f87f1e149bd1d203eb6`

```dockerfile
```

-	Layers:
	-	`sha256:c78042b82765ad7cee87df2e7570a075f755595ccbdea600c70fe7d015c07b66`  
		Last Modified: Sat, 19 Dec 2026 03:22:51 GMT  
		Size: 4.3 MB (4338759 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8d3163cb2f8b0e7d2716e1813b0d82aaa9ebb3abd1d4d1a32d4c2996604d1a93`  
		Last Modified: Sat, 19 Dec 2026 03:22:51 GMT  
		Size: 16.5 KB (16465 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-11-lein-2.13.1-bookworm` - linux; ppc64le

```console
$ docker pull clojure@sha256:2148f05ddb08ae26510630461276e4a3066a9e56871ef097f5ae778b095e0b16
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **209.6 MB (209556499 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a050390180ede0ee8ecb6e72dc62e3ff556ac98c73a1ece09fbff70af0bc33c3`
-	Default Command: `["lein","repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'bookworm' '@1795392000'
# Wed, 02 Dec 2026 07:53:30 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 07:53:30 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Wed, 02 Dec 2026 07:53:30 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 07:53:30 GMT
ENV LEIN_VERSION=2.13.1
# Wed, 02 Dec 2026 07:53:30 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Wed, 02 Dec 2026 07:53:30 GMT
WORKDIR /tmp
# Wed, 02 Dec 2026 07:56:02 GMT
RUN set -eux; apt-get update && apt-get install -y make maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Wed, 02 Dec 2026 07:56:02 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Wed, 02 Dec 2026 07:56:02 GMT
ENV LEIN_ROOT=1
# Wed, 02 Dec 2026 07:56:06 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Wed, 02 Dec 2026 07:56:06 GMT
CMD ["lein" "repl"]
```

-	Layers:
	-	`sha256:936a6a1e0c40eccb1f23047919ed843c0c969e4e372431764e94fd25b358e9c4`  
		Last Modified: Tue, 24 Nov 2026 03:39:19 GMT  
		Size: 52.4 MB (52368504 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0a2f3a8045e4539a19bb1fd29b190ebdc41ff23674a7ac0d6a1b0bc4fa786f53`  
		Last Modified: Wed, 02 Dec 2026 07:56:45 GMT  
		Size: 132.3 MB (132316701 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0e8622cc535c00325eae48ca55b7f65b4f32fcaea68bfef0e09298a39743fcce`  
		Last Modified: Wed, 02 Dec 2026 07:56:42 GMT  
		Size: 20.4 MB (20356049 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:98d325740b9270c464ef9c62a2d88a1e9c47bc4bab60b353f387385add1045a9`  
		Last Modified: Wed, 02 Dec 2026 07:56:41 GMT  
		Size: 4.5 MB (4515213 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-11-lein-2.13.1-bookworm` - unknown; unknown

```console
$ docker pull clojure@sha256:43e478cdb82212ab6c52a9d1606931e500c8be821991164a7bfb9fc09e4f3211
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.3 MB (4323908 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:61e9336573793e65e32f099471891f49210872477867adb08c2eddee51ad0ed9`

```dockerfile
```

-	Layers:
	-	`sha256:b1f07c5a50775a71a22baac76c8d27ef77839198fc15382322cb625225886eb5`  
		Last Modified: Wed, 02 Dec 2026 07:56:41 GMT  
		Size: 4.3 MB (4307520 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:01e627708456b71af7372a7ee16fee4f86afcb96197cf6c811da42190aa5d031`  
		Last Modified: Wed, 02 Dec 2026 07:56:40 GMT  
		Size: 16.4 KB (16388 bytes)  
		MIME: application/vnd.in-toto+json
