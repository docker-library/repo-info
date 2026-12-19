## `clojure:temurin-11-lein-2.13.1-bookworm-slim`

```console
$ docker pull clojure@sha256:b1749a44d8c93efe73be0bce27a0a583ce876f1a26256339bfd82a5fd7801dc7
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `clojure:temurin-11-lein-2.13.1-bookworm-slim` - linux; amd64

```console
$ docker pull clojure@sha256:f3d7a52c88a1b308cc9fe7cb21058e0958406250cf72606d38a4c161e004d61c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **196.8 MB (196786737 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:76b67fcbbfc3ba33ccc2cac2eb0725c7530331747994823f1ccc9e885159454c`
-	Default Command: `["lein","repl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 03:12:21 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 19 Dec 2026 03:12:21 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 19 Dec 2026 03:12:21 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 03:12:21 GMT
ENV LEIN_VERSION=2.13.1
# Sat, 19 Dec 2026 03:12:21 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Sat, 19 Dec 2026 03:12:21 GMT
WORKDIR /tmp
# Sat, 19 Dec 2026 03:13:27 GMT
RUN set -eux; apt-get update && apt-get install -y maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Sat, 19 Dec 2026 03:13:27 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Sat, 19 Dec 2026 03:13:27 GMT
ENV LEIN_ROOT=1
# Sat, 19 Dec 2026 03:13:28 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Sat, 19 Dec 2026 03:13:28 GMT
CMD ["lein" "repl"]
```

-	Layers:
	-	`sha256:4f533ded413922a274cb1da49863b31e97ccade8007d1238b7644a7534bc3200`  
		Last Modified: Sat, 19 Dec 2026 01:16:14 GMT  
		Size: 28.3 MB (28253783 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8fdd73c1de9d3b355b31a3ceadbb1b266fd7e5e774b952e7308b5474b116394f`  
		Last Modified: Sat, 19 Dec 2026 03:14:27 GMT  
		Size: 145.9 MB (145945779 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8d22c2705badedf74899d6c5bd5e5f1166b53b8cba5b8b68fe91e2cf2cecd17c`  
		Last Modified: Sat, 19 Dec 2026 03:14:24 GMT  
		Size: 18.1 MB (18071972 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6aea71c53fe87fc02ec4708d9e7f21938850518ea6d78624a278272762b7d81e`  
		Last Modified: Sat, 19 Dec 2026 03:14:23 GMT  
		Size: 4.5 MB (4515171 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-11-lein-2.13.1-bookworm-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:a3265d7e134742a0383e6e53ff703af0a3246ecd0bcfe3243c8dcfc466180d03
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.8 MB (2803478 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f5328320d41063b9650a44dababce0f98e1b0121e850913b0efea9a9f4582a89`

```dockerfile
```

-	Layers:
	-	`sha256:35cc78982a30965131c2a8f2e4420fe68ebe7485c715de671ac78d3fea57ef40`  
		Last Modified: Sat, 19 Dec 2026 03:14:23 GMT  
		Size: 2.8 MB (2787105 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4b372f47d6bc4d3d0f31dde3074140253c4d92b9de5415f434bf709880f106a4`  
		Last Modified: Sat, 19 Dec 2026 03:14:23 GMT  
		Size: 16.4 KB (16373 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-11-lein-2.13.1-bookworm-slim` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:2cda134d11c3b9a5f75e90ded10eedc9d3fa8dedd0f590405354ac9dfc617934
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **193.2 MB (193239879 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1f17977ab0f9f2baf11717131be1396b712997ca626147b26e08440bd97526c8`
-	Default Command: `["lein","repl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 03:21:01 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 19 Dec 2026 03:21:01 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 19 Dec 2026 03:21:01 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 03:21:01 GMT
ENV LEIN_VERSION=2.13.1
# Sat, 19 Dec 2026 03:21:01 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Sat, 19 Dec 2026 03:21:01 GMT
WORKDIR /tmp
# Sat, 19 Dec 2026 03:22:08 GMT
RUN set -eux; apt-get update && apt-get install -y maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Sat, 19 Dec 2026 03:22:08 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Sat, 19 Dec 2026 03:22:08 GMT
ENV LEIN_ROOT=1
# Sat, 19 Dec 2026 03:22:09 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Sat, 19 Dec 2026 03:22:09 GMT
CMD ["lein" "repl"]
```

-	Layers:
	-	`sha256:e8aec582d9747d2837a39db4c7b4a443b1e28562159b1ad600f6237f25b83900`  
		Last Modified: Sat, 19 Dec 2026 01:15:56 GMT  
		Size: 28.2 MB (28154115 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fc64861f3868e85ffdef40425d1bb3c35f5bce843065603c7b3538b5a4358b5f`  
		Last Modified: Sat, 19 Dec 2026 03:23:02 GMT  
		Size: 142.7 MB (142664225 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:79141abdff1478083356229361e2bcb1bdf0c5fef805ae894e42652f88a63972`  
		Last Modified: Sat, 19 Dec 2026 03:22:59 GMT  
		Size: 17.9 MB (17906315 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ce824ee6d0b57ab3f5a963d10e31a8a13b4eb6a0afdf030de905a2357c6d9651`  
		Last Modified: Sat, 19 Dec 2026 03:22:59 GMT  
		Size: 4.5 MB (4515192 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-11-lein-2.13.1-bookworm-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:35a02f0cdef3cf2422876a46736c021ecd8f95df51e955b2ff7d443f9f7deb31
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.8 MB (2803833 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:15229e4ed2937ec0988c6a207e606d046ce8a63dd0d8473b04adfc75de78aa05`

```dockerfile
```

-	Layers:
	-	`sha256:58930720b149b78e7d1b1c0a52ffe6bb705a6f9783753746a0904afc316bc246`  
		Last Modified: Sat, 19 Dec 2026 03:22:59 GMT  
		Size: 2.8 MB (2787338 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:957ad92781958fc2af281a073fec1534144477f116581ebb6b9b5f6050298234`  
		Last Modified: Sat, 19 Dec 2026 03:22:59 GMT  
		Size: 16.5 KB (16495 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-11-lein-2.13.1-bookworm-slim` - linux; ppc64le

```console
$ docker pull clojure@sha256:e83c4cc898b604b3afdfba17a773812a9993677bed4fcd89efdef7fba2680ec3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **187.2 MB (187205041 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:eccb5f2eebe8f94139170e64302395c8341cda511092b77b828a3c0e106f8d1f`
-	Default Command: `["lein","repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'bookworm' '@1795392000'
# Wed, 02 Dec 2026 07:53:50 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 07:53:50 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Wed, 02 Dec 2026 07:53:50 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 07:53:50 GMT
ENV LEIN_VERSION=2.13.1
# Wed, 02 Dec 2026 07:53:50 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Wed, 02 Dec 2026 07:53:50 GMT
WORKDIR /tmp
# Wed, 02 Dec 2026 07:56:25 GMT
RUN set -eux; apt-get update && apt-get install -y maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Wed, 02 Dec 2026 07:56:25 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Wed, 02 Dec 2026 07:56:25 GMT
ENV LEIN_ROOT=1
# Wed, 02 Dec 2026 07:56:29 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Wed, 02 Dec 2026 07:56:29 GMT
CMD ["lein" "repl"]
```

-	Layers:
	-	`sha256:a6a60ee161e1a240cbcc7442cf284ad6d493b1dd2b14668095ddc44fbce029cc`  
		Last Modified: Tue, 24 Nov 2026 03:39:18 GMT  
		Size: 32.1 MB (32093504 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:495e9d7ec3a1ace00701ba1c61d68e6b5efa4050cfe69bcca0d62db6ac8899a2`  
		Last Modified: Wed, 02 Dec 2026 07:57:05 GMT  
		Size: 132.3 MB (132316695 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:11014c447211e6eb89cdde6465dfe33f9712f7105c524ef52ad46a76a854a3d9`  
		Last Modified: Wed, 02 Dec 2026 07:57:02 GMT  
		Size: 18.3 MB (18279601 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4724a0c2fb00df6a493f1895171367c1660353cf05c611dcd6008b2d0bc11e54`  
		Last Modified: Wed, 02 Dec 2026 07:57:02 GMT  
		Size: 4.5 MB (4515209 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-11-lein-2.13.1-bookworm-slim` - unknown; unknown

```console
$ docker pull clojure@sha256:9693854915d84a6fef5f07b7001b3e33a2b4968986d777381cbb2841e13bb014
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.8 MB (2772229 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7381132eca9a01cb4786f6c6146ab98a168d4723720ae9a229fce5792994f061`

```dockerfile
```

-	Layers:
	-	`sha256:79d3dcc1126df8e7494511c9737ae3509ae1dbaa9a55d3add9492102857dfff4`  
		Last Modified: Wed, 02 Dec 2026 07:57:02 GMT  
		Size: 2.8 MB (2755811 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:868a2e9ae34647fabeeeea55d9cb46140a3ac7df4e3e955662c64a131ac9636b`  
		Last Modified: Wed, 02 Dec 2026 07:57:01 GMT  
		Size: 16.4 KB (16418 bytes)  
		MIME: application/vnd.in-toto+json
