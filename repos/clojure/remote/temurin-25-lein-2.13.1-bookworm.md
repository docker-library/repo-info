## `clojure:temurin-25-lein-2.13.1-bookworm`

```console
$ docker pull clojure@sha256:ffbfd4546b6610e8e689c2376d6e2225e343764e66aba34c5072615cc6496ff6
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `clojure:temurin-25-lein-2.13.1-bookworm` - linux; amd64

```console
$ docker pull clojure@sha256:fde6df830c405e80852260f34d06780f2d54f65b0f556afcddb06d9da15d0eb1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **165.8 MB (165796482 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c7a21c132f97fdbf59454b61846389ee404803896ff5d00f7702c93f01212716`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["repl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 03:16:52 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 19 Dec 2026 03:16:52 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 19 Dec 2026 03:16:52 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 03:16:52 GMT
ENV LEIN_VERSION=2.13.1
# Sat, 19 Dec 2026 03:16:52 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Sat, 19 Dec 2026 03:16:52 GMT
WORKDIR /tmp
# Sat, 19 Dec 2026 03:18:01 GMT
RUN set -eux; apt-get update && apt-get install -y make maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Sat, 19 Dec 2026 03:18:01 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Sat, 19 Dec 2026 03:18:01 GMT
ENV LEIN_ROOT=1
# Sat, 19 Dec 2026 03:18:03 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Sat, 19 Dec 2026 03:18:03 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Sat, 19 Dec 2026 03:18:03 GMT
ENTRYPOINT ["entrypoint"]
# Sat, 19 Dec 2026 03:18:03 GMT
CMD ["repl"]
```

-	Layers:
	-	`sha256:7a0f09ed50fc45b7720dfd8e71b473402e44de0efabdc9f035e153a488a19033`  
		Last Modified: Sat, 19 Dec 2026 01:15:57 GMT  
		Size: 48.5 MB (48533776 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7eef29514b8eff5da7e240e89c9aed26b2bb648882a3dd8ab4048ddb48a4e92c`  
		Last Modified: Sat, 19 Dec 2026 03:18:56 GMT  
		Size: 92.6 MB (92613953 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d744c3915a5d784501a3c6998982b1f5fbace2693f1c9707fb9680748b2a6dd8`  
		Last Modified: Sat, 19 Dec 2026 03:18:54 GMT  
		Size: 20.1 MB (20132628 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:379584cf8d4b0d9ededb6f71418b55fec9a636392492bf71a63eaa51147473ed`  
		Last Modified: Sat, 19 Dec 2026 03:18:54 GMT  
		Size: 4.5 MB (4515195 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a215b1dac5763b4ed60a3fe0197d85146ee84dd63d642785dabc7a02520c8208`  
		Last Modified: Sat, 19 Dec 2026 03:18:54 GMT  
		Size: 898.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-25-lein-2.13.1-bookworm` - unknown; unknown

```console
$ docker pull clojure@sha256:f5dee3d37b97872b0f77ed3ef8736ccdd25d757a6fda70c5ab315f8a27444436
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.3 MB (4308529 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f9a2f0f744dd78b814cccedc6fbc0b3856bec4dd5fafc8607e64df787674c9f3`

```dockerfile
```

-	Layers:
	-	`sha256:c399d6b2bcc2a84c0b76dba5e15753d4ff434ac1e08c3af7b99198f09b372536`  
		Last Modified: Sat, 19 Dec 2026 03:18:54 GMT  
		Size: 4.3 MB (4288304 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:7ad3a8add31742358e20fde77a8c1dcf792f3b03d89262f0623ed1a37c62c49c`  
		Last Modified: Sat, 19 Dec 2026 03:18:53 GMT  
		Size: 20.2 KB (20225 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-25-lein-2.13.1-bookworm` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:2e2cc0ea83a25ed2da3d3f5813f1e40db7306c5b38e72bbfec093e8ff6882d0c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **164.5 MB (164468312 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ab931f17b2e0d04fa7c0419337f7b705583578a6a742301ef0937412ec2250ef`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["repl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 03:25:47 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Sat, 19 Dec 2026 03:25:47 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Sat, 19 Dec 2026 03:25:47 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 03:25:47 GMT
ENV LEIN_VERSION=2.13.1
# Sat, 19 Dec 2026 03:25:47 GMT
ENV LEIN_INSTALL=/usr/local/bin/
# Sat, 19 Dec 2026 03:25:47 GMT
WORKDIR /tmp
# Sat, 19 Dec 2026 03:26:57 GMT
RUN set -eux; apt-get update && apt-get install -y make maven git gnupg && rm -rf /var/lib/apt/lists/* && export GNUPGHOME="$(mktemp -d)" && export LEIN_ROOT=1 && mkdir -p $LEIN_INSTALL /usr/share/java /root/.lein && gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys 9D13D9426A0814B3373CF5E3D8A8243577A7859F && [ "$(gpg --batch --with-colons --list-keys | awk -F: '$1 == "fpr" && prev == "pub" { print $10 } { prev = $1 }')" = "9D13D9426A0814B3373CF5E3D8A8243577A7859F" ] && git clone --depth 1 --branch $LEIN_VERSION https://codeberg.org/leiningen/leiningen.git && cd leiningen && git verify-tag $LEIN_VERSION && [ "$(git rev-parse HEAD)" = "d109a01c2bc295c1ed218ed335c36481938b745b" ] && ( cd leiningen-core && mvn -B -q -DskipTests install && mvn -B -q dependency:build-classpath -Dmdep.outputFile=.lein-bootstrap ) && bin/lein uberjar && install -m 0644 target/leiningen-$LEIN_VERSION-standalone.jar /usr/share/java/leiningen-$LEIN_VERSION-standalone.jar && install -m 0755 bin/lein-pkg $LEIN_INSTALL/lein && gpgconf --kill all && cd /tmp && rm -rf /tmp/leiningen /root/.m2 "$GNUPGHOME" && apt-get purge -y --auto-remove maven git gnupg # buildkit
# Sat, 19 Dec 2026 03:26:57 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/bin/
# Sat, 19 Dec 2026 03:26:57 GMT
ENV LEIN_ROOT=1
# Sat, 19 Dec 2026 03:26:59 GMT
RUN echo '(defproject dummy "" :dependencies [[org.clojure/clojure "1.12.5"]])' > project.clj   && lein deps && rm project.clj # buildkit
# Sat, 19 Dec 2026 03:26:59 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Sat, 19 Dec 2026 03:26:59 GMT
ENTRYPOINT ["entrypoint"]
# Sat, 19 Dec 2026 03:26:59 GMT
CMD ["repl"]
```

-	Layers:
	-	`sha256:100f19ce285856fb5d4ea208918929481fc18e73f4b87af515524504594d85d7`  
		Last Modified: Sat, 19 Dec 2026 01:15:51 GMT  
		Size: 48.4 MB (48431337 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ce58d10c4e9f47e15e35f56fd292f91007a69866de11dc311ceb19d754d33165`  
		Last Modified: Sat, 19 Dec 2026 03:27:51 GMT  
		Size: 91.6 MB (91553886 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5c0e6160e6527aa541a1086ca0f4894e201d1c9828151243530f43f7598a9e65`  
		Last Modified: Sat, 19 Dec 2026 03:27:50 GMT  
		Size: 20.0 MB (19966947 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:efa346c0940c58ffcf7bdaa43c14af4d8ffc4f16add8d32d3081fb93f80d944d`  
		Last Modified: Sat, 19 Dec 2026 03:27:49 GMT  
		Size: 4.5 MB (4515215 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:56e985fa069208b64f24d6f760837e954e7c4d0199b207c8dd6697be53a06a74`  
		Last Modified: Sat, 19 Dec 2026 03:27:49 GMT  
		Size: 895.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-25-lein-2.13.1-bookworm` - unknown; unknown

```console
$ docker pull clojure@sha256:c80dd5bbd997984e2f398820e55c291f728eae47e0fa48af9538b3dd501e1096
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.3 MB (4308406 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:47a0e686f49da4f2c65600d0f000180c6db1446425caae94e50f1294811f8bec`

```dockerfile
```

-	Layers:
	-	`sha256:d0df71af538d413f7bda8e06ce561c3172bafaf4e16ab73f1693e3a59053d31f`  
		Last Modified: Sat, 19 Dec 2026 03:27:49 GMT  
		Size: 4.3 MB (4287988 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:808affe13e6ff3c8b96b19fd6c53b3ee6abe5ec9306b0a0dca5fc3d220d0acaf`  
		Last Modified: Sat, 19 Dec 2026 03:27:49 GMT  
		Size: 20.4 KB (20418 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-25-lein-2.13.1-bookworm` - linux; ppc64le

```console
$ docker pull clojure@sha256:200344c608d14ba32a2d726a768c19da7cd7aa68e6d95196d3814c39608eff76
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **167.4 MB (167358813 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:912818be5127eb56d1122c0a74a5a659def850d3090f586c3947ce2386874bb6`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["repl"]`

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
# Sat, 19 Dec 2026 10:44:51 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Sat, 19 Dec 2026 10:44:51 GMT
ENTRYPOINT ["entrypoint"]
# Sat, 19 Dec 2026 10:44:51 GMT
CMD ["repl"]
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
	-	`sha256:f2a2e54aa565e7003f22e3424eaa7b56a2a9c4acb1ceeccbb89a4b24c9de578d`  
		Last Modified: Sat, 19 Dec 2026 10:45:47 GMT  
		Size: 895.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-25-lein-2.13.1-bookworm` - unknown; unknown

```console
$ docker pull clojure@sha256:8441146d05834141cef85b03844f6bc0d59de77a5e09731749619e38b5a4ad6f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.3 MB (4291184 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:109e6ea62bad1d48464c8cbf679c85b2e825d403128b6da697703d25b3cd8460`

```dockerfile
```

-	Layers:
	-	`sha256:73ce848b9d4140f2ce274753aaf2fdd12c68c73e7eb44bb74c48b9587ad60dc8`  
		Last Modified: Sat, 19 Dec 2026 10:45:47 GMT  
		Size: 4.3 MB (4271832 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:297d93f2ccac0e69cd13d39d8a900ab81770ab481a65862ad694c1b9ef6b2afc`  
		Last Modified: Sat, 19 Dec 2026 10:45:47 GMT  
		Size: 19.4 KB (19352 bytes)  
		MIME: application/vnd.in-toto+json
