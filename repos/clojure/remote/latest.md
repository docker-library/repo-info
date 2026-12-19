## `clojure:latest`

```console
$ docker pull clojure@sha256:8f389a9e41e69930d95c8bde96e1d04688069751beba778838b046b950577d3c
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `clojure:latest` - linux; amd64

```console
$ docker pull clojure@sha256:0638b46d78e774e75c6e42d0ad5749940ce23d12cd956b9d711e2e9b8edf70e1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **237.9 MB (237881793 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cbea23c7cf062de8160c9daa023689f8b02253862b840b21fbdcba0405860336`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 03:11:11 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 19 Dec 2026 03:11:11 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 19 Dec 2026 03:11:11 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 03:11:11 GMT
ENV LEIN_VERSION=2.13.1
# Sat, 19 Dec 2026 03:11:11 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Sat, 19 Dec 2026 03:11:11 GMT
WORKDIR /tmp
# Sat, 19 Dec 2026 03:12:20 GMT
RUN set -eux; apt-get update && apt-get install -y make maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Sat, 19 Dec 2026 03:12:20 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Sat, 19 Dec 2026 03:12:20 GMT
ENV LEIN_ROOT=1
# Sat, 19 Dec 2026 03:12:22 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Sat, 19 Dec 2026 03:12:22 GMT
ENV CLOJURE_VERSION=1.12.8.1686
# Sat, 19 Dec 2026 03:12:22 GMT
WORKDIR /tmp
# Sat, 19 Dec 2026 03:12:34 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "c688df4b6a1308e9361d04592ccca57b4c206c1bf9cb77e65fc814954ecdf86e *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Sat, 19 Dec 2026 03:12:34 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Sat, 19 Dec 2026 03:12:34 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Sat, 19 Dec 2026 03:12:34 GMT
ENTRYPOINT ["entrypoint"]
# Sat, 19 Dec 2026 03:12:34 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:7a0f09ed50fc45b7720dfd8e71b473402e44de0efabdc9f035e153a488a19033`  
		Last Modified: Sat, 19 Dec 2026 01:15:57 GMT  
		Size: 48.5 MB (48533776 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4295602ad9031cf9838b4e6bf4c0b0b140050958ca9b754e8f07855d6285f359`  
		Last Modified: Sat, 19 Dec 2026 03:13:22 GMT  
		Size: 92.6 MB (92613944 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ce2e485b4739c1bfbda0a2acda85c6e0d384b4bbe86900f1e01732d16f238e30`  
		Last Modified: Sat, 19 Dec 2026 03:13:20 GMT  
		Size: 20.1 MB (20132547 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7c9a185aab6e7fe0f5050bcaef22779502e2bca4780a44cba5c4ad05eae5c8e7`  
		Last Modified: Sat, 19 Dec 2026 03:13:19 GMT  
		Size: 4.5 MB (4515218 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7e70889f681d827167c80019273b314ebec12dcf0bb3779b690246573090d55f`  
		Last Modified: Sat, 19 Dec 2026 03:13:22 GMT  
		Size: 72.1 MB (72084733 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c6fd81cd144e6ce3cae50cb8c6e9deb3d4919d1643fb012fbb9e256ecab6fa7d`  
		Last Modified: Sat, 19 Dec 2026 03:13:20 GMT  
		Size: 614.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f5938836e299a296065088d795c3ae246f318c3628a9eb7d056e431d319eb7cc`  
		Last Modified: Sat, 19 Dec 2026 03:13:21 GMT  
		Size: 897.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:latest` - unknown; unknown

```console
$ docker pull clojure@sha256:eb2c858be70d4d85e8bcca37cff77af1b38beba9889c59f8e6cd4e740dcb2497
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.5 MB (7528950 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a07a545e2649c4f64123e375f8b2a2b0da30ad70bfaf2cf6b3a3c5b83c391133`

```dockerfile
```

-	Layers:
	-	`sha256:b9393ca4aafeb0357e0a13dbfa634c246a86460cc81afff5dc770f85688afca9`  
		Last Modified: Sat, 19 Dec 2026 03:13:19 GMT  
		Size: 7.5 MB (7503379 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:98d94c098f92c8e86245b58d8c69c74cf0856331b1a793e6792d2f7d750f5a55`  
		Last Modified: Sat, 19 Dec 2026 03:13:18 GMT  
		Size: 25.6 KB (25571 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:latest` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:69f1f2e44c6834e0d4b27a8a03ed19fbc21a59791176a72f0e7d7c6cf1e8e046
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **236.7 MB (236724948 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:83f249757f8a030899cfcdfba0c07476f66adf0b723896593098cfcbf1fb1a27`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 03:19:53 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 19 Dec 2026 03:19:53 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 19 Dec 2026 03:19:53 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 03:19:53 GMT
ENV LEIN_VERSION=2.13.1
# Sat, 19 Dec 2026 03:19:53 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Sat, 19 Dec 2026 03:19:53 GMT
WORKDIR /tmp
# Sat, 19 Dec 2026 03:21:03 GMT
RUN set -eux; apt-get update && apt-get install -y make maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Sat, 19 Dec 2026 03:21:03 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Sat, 19 Dec 2026 03:21:03 GMT
ENV LEIN_ROOT=1
# Sat, 19 Dec 2026 03:21:05 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Sat, 19 Dec 2026 03:21:05 GMT
ENV CLOJURE_VERSION=1.12.8.1686
# Sat, 19 Dec 2026 03:21:05 GMT
WORKDIR /tmp
# Sat, 19 Dec 2026 03:21:19 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "c688df4b6a1308e9361d04592ccca57b4c206c1bf9cb77e65fc814954ecdf86e *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Sat, 19 Dec 2026 03:21:19 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Sat, 19 Dec 2026 03:21:19 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Sat, 19 Dec 2026 03:21:19 GMT
ENTRYPOINT ["entrypoint"]
# Sat, 19 Dec 2026 03:21:19 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:100f19ce285856fb5d4ea208918929481fc18e73f4b87af515524504594d85d7`  
		Last Modified: Sat, 19 Dec 2026 01:15:51 GMT  
		Size: 48.4 MB (48431337 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:00e701c3065b5a2a7ef84af6bc648b2f81a0ffbcffd9878d1a748909c7e261cb`  
		Last Modified: Sat, 19 Dec 2026 03:22:15 GMT  
		Size: 91.6 MB (91553887 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:53144a61b4cab00731833262a6c07cfb42d2d848d9a3aa0c6cc0aaa9b8ff7642`  
		Last Modified: Sat, 19 Dec 2026 03:22:12 GMT  
		Size: 20.0 MB (19966873 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f230b84a3013abc9ecad001cffa48dd57dd1feb1eef47114a1e5d97c840ef60d`  
		Last Modified: Sat, 19 Dec 2026 03:22:11 GMT  
		Size: 4.5 MB (4515198 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:deefa6ce357e4fe0993c5d65605731e8fcf98ace545ab2ec11831537c886c2a9`  
		Last Modified: Sat, 19 Dec 2026 03:22:14 GMT  
		Size: 72.3 MB (72256076 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3c324e8cbe9fd677cbf0ff382071879cb083fec32b9a7eecab5f45e4e41aec02`  
		Last Modified: Sat, 19 Dec 2026 03:22:13 GMT  
		Size: 615.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3ad595fcb936819e84571ab0ca171142b41be458ade494db2a2bf207c3b5f44c`  
		Last Modified: Sat, 19 Dec 2026 03:22:14 GMT  
		Size: 898.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:latest` - unknown; unknown

```console
$ docker pull clojure@sha256:ae4d4d1f348941ad29ee1a3eb93f73f9eed452165879ae4a112a7b7f5e848df4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.5 MB (7534810 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7d918103738e9dcfd9ffbc55b65ac09a267565177261969b52d6e3020d0baca4`

```dockerfile
```

-	Layers:
	-	`sha256:3271fdf3724b7a80ee9cb8e0f2db7f3b82df87810a056f0308621abe83a0220a`  
		Last Modified: Sat, 19 Dec 2026 03:22:11 GMT  
		Size: 7.5 MB (7509115 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:da8764490db8f349b6d8074acad7ce86a58c7ab0095ca688d945acf5902a5295`  
		Last Modified: Sat, 19 Dec 2026 03:22:11 GMT  
		Size: 25.7 KB (25695 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:latest` - linux; ppc64le

```console
$ docker pull clojure@sha256:11759ad33d067aaf6521838c94d21b49aa4ca500153165cec93030a81abb1489
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **245.1 MB (245061899 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f75e2a6554f40fa0e68c0bebaf9d70950380fb04dc7d6a4eeb0d603cc121876e`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 09:55:26 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 19 Dec 2026 09:55:26 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 19 Dec 2026 09:55:26 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 09:55:26 GMT
ENV LEIN_VERSION=2.13.1
# Sat, 19 Dec 2026 09:55:26 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Sat, 19 Dec 2026 09:55:27 GMT
WORKDIR /tmp
# Sat, 19 Dec 2026 09:57:55 GMT
RUN set -eux; apt-get update && apt-get install -y make maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Sat, 19 Dec 2026 09:57:55 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Sat, 19 Dec 2026 09:57:55 GMT
ENV LEIN_ROOT=1
# Sat, 19 Dec 2026 09:57:58 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Sat, 19 Dec 2026 09:57:58 GMT
ENV CLOJURE_VERSION=1.12.8.1686
# Sat, 19 Dec 2026 09:57:59 GMT
WORKDIR /tmp
# Sat, 19 Dec 2026 09:58:35 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "c688df4b6a1308e9361d04592ccca57b4c206c1bf9cb77e65fc814954ecdf86e *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Sat, 19 Dec 2026 09:58:36 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Sat, 19 Dec 2026 09:58:36 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Sat, 19 Dec 2026 09:58:36 GMT
ENTRYPOINT ["entrypoint"]
# Sat, 19 Dec 2026 09:58:36 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:3ca6c6372adfd8daad98d5b6cc189a99f9807303b30f3e05015b6e191c16b9ad`  
		Last Modified: Sat, 19 Dec 2026 01:15:23 GMT  
		Size: 52.4 MB (52366796 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:af1dc1c74d5efb29579b5ed2d14d7397d156f731852d83dcfc881f18870dc8cb`  
		Last Modified: Sat, 19 Dec 2026 10:00:15 GMT  
		Size: 90.1 MB (90119584 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2b560e98cf1a512a341f9fe416f205da7088b3f97d1534a76ed332d82abb9712`  
		Last Modified: Sat, 19 Dec 2026 10:00:01 GMT  
		Size: 20.4 MB (20356291 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:56edaac0a7175eb35f190273775ae2ae31b29aa857f068a1ee9b3844cea427f4`  
		Last Modified: Sat, 19 Dec 2026 10:00:00 GMT  
		Size: 4.5 MB (4515215 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4866dbf01ad589e3ef660d94e0beaa104d35253673cb6bd62d5faff3aa9a3c18`  
		Last Modified: Sat, 19 Dec 2026 10:00:15 GMT  
		Size: 77.7 MB (77702440 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9d9d1a729d8449c26b438b54f9585e259f406de7c0c6b16da23b51a738ce8d54`  
		Last Modified: Sat, 19 Dec 2026 10:00:01 GMT  
		Size: 611.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b724c16fdbdf650ea75ddd7e01c11baf0341741b404e33a0b33a075e1976c690`  
		Last Modified: Sat, 19 Dec 2026 10:00:07 GMT  
		Size: 898.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:latest` - unknown; unknown

```console
$ docker pull clojure@sha256:eb1a6c9b1e5878ca210d3b1df33b7893d30a8857bd436a566610b396bb883880
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.5 MB (7515933 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a8cad5fab5325ee14a26fd2390de4da4d3b7468eaa1d96764464347d518af954`

```dockerfile
```

-	Layers:
	-	`sha256:869af0c2d3caa188f341b672a28f24f820e787fbfcb1d459b32a15ca6ae1a605`  
		Last Modified: Sat, 19 Dec 2026 10:00:00 GMT  
		Size: 7.5 MB (7490322 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:443e29737f66197dac47c0f36fa62474b0576278cfe10419fc29273713f71e8b`  
		Last Modified: Sat, 19 Dec 2026 09:59:59 GMT  
		Size: 25.6 KB (25611 bytes)  
		MIME: application/vnd.in-toto+json
