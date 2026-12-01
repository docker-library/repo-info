## `clojure:temurin-21-tools-deps-1.12.7.1681-trixie`

```console
$ docker pull clojure@sha256:9d3f25d56950dcb8cc7b0817ee42910426ddde76992abc280a9ea6ff9cc1efe5
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `clojure:temurin-21-tools-deps-1.12.7.1681-trixie` - linux; amd64

```console
$ docker pull clojure@sha256:ebd5bfcc20705013cdcf7ba441d85b7ff266fef78a33b0291bfabd4c752d953b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **290.4 MB (290433685 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2d8ac771ca828c35caca6849bcc6ef143076893abd1af564e4cc90f2f082cdc2`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Mon, 30 Nov 2026 20:14:49 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 20:14:49 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 30 Nov 2026 20:14:49 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 20:14:49 GMT
ENV CLOJURE_VERSION=1.12.7.1681
# Mon, 30 Nov 2026 20:14:49 GMT
WORKDIR /tmp
# Mon, 30 Nov 2026 20:15:05 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "4b0d4df753c477683c6237906e65cdaad1d30ab6283b3afe8abfbaca48e90120 *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Mon, 30 Nov 2026 20:15:05 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Mon, 30 Nov 2026 20:15:05 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Mon, 30 Nov 2026 20:15:05 GMT
ENTRYPOINT ["entrypoint"]
# Mon, 30 Nov 2026 20:15:05 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:133e21d3e00f3d2179ee10bc16a86f143abd8d09d42089b8b8542a3f01c80448`  
		Last Modified: Tue, 24 Nov 2026 03:40:25 GMT  
		Size: 49.4 MB (49409288 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:80e080b464a65f964a7424b3d8c743fd2564ae44827910632956843023e1a77a`  
		Last Modified: Mon, 30 Nov 2026 20:15:28 GMT  
		Size: 158.4 MB (158440948 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0e061d250f1124cbfc88b7646c407ced4dc4b5de0e16318062c116164b663115`  
		Last Modified: Mon, 30 Nov 2026 20:15:27 GMT  
		Size: 82.6 MB (82581909 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:560d8062810ec40afe5e0dc597e08552d8509cc2711488a13dff2efad1c2696e`  
		Last Modified: Mon, 30 Nov 2026 20:15:23 GMT  
		Size: 612.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:14786983201c33003a048731206c95c80be865ee5aa40169bff5eab58e07d429`  
		Last Modified: Mon, 30 Nov 2026 20:15:23 GMT  
		Size: 896.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-21-tools-deps-1.12.7.1681-trixie` - unknown; unknown

```console
$ docker pull clojure@sha256:eb44ae5b116b5651cf96e187160b4ade070fcaf2cff19080a26b7d7927e38f51
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.5 MB (7493774 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:35f90c10e62f9e6f36e3456ed0aebd83c1b2295d086d17071b42b60ea45649c9`

```dockerfile
```

-	Layers:
	-	`sha256:9002c7cd9b8ed09177d3ce886b1d40561ca0693d4d4c7ff0048f4c32f5c2484c`  
		Last Modified: Mon, 30 Nov 2026 20:15:24 GMT  
		Size: 7.5 MB (7477867 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6d67a00904a72ed4db629679efe7394529715de55c30213d22af2f9ecdc9dad2`  
		Last Modified: Mon, 30 Nov 2026 20:15:23 GMT  
		Size: 15.9 KB (15907 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-21-tools-deps-1.12.7.1681-trixie` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:3b72441e0a4fd0a73b07869293a8edc9f970f7305078242b291019dc643577ea
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **288.9 MB (288903830 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:df555291a000b3e89fe9ae30e665540c082cbdec16926a51f2aeda92f1e80328`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1795392000'
# Mon, 30 Nov 2026 20:09:02 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 20:09:02 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 30 Nov 2026 20:09:02 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 20:09:02 GMT
ENV CLOJURE_VERSION=1.12.7.1681
# Mon, 30 Nov 2026 20:09:02 GMT
WORKDIR /tmp
# Mon, 30 Nov 2026 20:09:20 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "4b0d4df753c477683c6237906e65cdaad1d30ab6283b3afe8abfbaca48e90120 *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Mon, 30 Nov 2026 20:09:21 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Mon, 30 Nov 2026 20:09:21 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Mon, 30 Nov 2026 20:09:21 GMT
ENTRYPOINT ["entrypoint"]
# Mon, 30 Nov 2026 20:09:21 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:6bf9dd8e528e8b59aba65241842ec43567ab9ff163d6d444bb4701ece0f11093`  
		Last Modified: Tue, 24 Nov 2026 03:40:31 GMT  
		Size: 49.8 MB (49770086 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dae691d7231b23359f3b15cba27d7e4d0c6825793bc0ba0d7fd6bc37bcba9209`  
		Last Modified: Mon, 30 Nov 2026 20:09:47 GMT  
		Size: 156.7 MB (156720666 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:af89cb2052ada805e2976246953636d564c6ac94d6929f8f1582971c28be83b8`  
		Last Modified: Mon, 30 Nov 2026 20:09:45 GMT  
		Size: 82.4 MB (82411539 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:18e4453c7ae34f1a6176b86a8d63745ef0586a74042945514770958489493597`  
		Last Modified: Mon, 30 Nov 2026 20:09:41 GMT  
		Size: 611.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f2049cc7f3764bdd9b243c98738b3ba307e3ed4dc3ef464994aebdaeea21ddd3`  
		Last Modified: Mon, 30 Nov 2026 20:09:41 GMT  
		Size: 896.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-21-tools-deps-1.12.7.1681-trixie` - unknown; unknown

```console
$ docker pull clojure@sha256:f425d7939033f1b99e43ad63ed79b24af08ba2caef0aa9810d1033f8eea95f31
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.5 MB (7500286 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b438d7bd320cde525c88bbb914affa25b98963b6c30ad83984a341003b4bc25a`

```dockerfile
```

-	Layers:
	-	`sha256:63725cfd5033559e57dae42c1459526233e4681568cc2b6317fb8acc835784ce`  
		Last Modified: Mon, 30 Nov 2026 20:09:41 GMT  
		Size: 7.5 MB (7484260 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1dfdf120c58db338735536089f1c907e76dd56244d13008cfc1ead290385ee8f`  
		Last Modified: Mon, 30 Nov 2026 20:09:41 GMT  
		Size: 16.0 KB (16026 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-21-tools-deps-1.12.7.1681-trixie` - linux; ppc64le

```console
$ docker pull clojure@sha256:60a7811d7b779412b7a9b206006b57e64bee1ce10d594fb0e68ef62ec06080a2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **298.8 MB (298831662 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3a34ce8408fffb47352639b6698db8bb7a65fb3389b0a6df7af9c77c9de550c5`
-	Entrypoint: `["entrypoint"]`
-	Default Command: `["-M","--repl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1795392000'
# Mon, 30 Nov 2026 22:56:24 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 22:56:24 GMT
COPY /opt/java/openjdk /opt/java/openjdk # buildkit
# Mon, 30 Nov 2026 22:56:24 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 22:56:24 GMT
ENV CLOJURE_VERSION=1.12.7.1681
# Mon, 30 Nov 2026 22:56:24 GMT
WORKDIR /tmp
# Mon, 30 Nov 2026 23:13:15 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "4b0d4df753c477683c6237906e65cdaad1d30ab6283b3afe8abfbaca48e90120 *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" && apt-get purge -y --auto-remove curl # buildkit
# Mon, 30 Nov 2026 23:13:15 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Mon, 30 Nov 2026 23:13:15 GMT
COPY entrypoint /usr/local/bin/entrypoint # buildkit
# Mon, 30 Nov 2026 23:13:15 GMT
ENTRYPOINT ["entrypoint"]
# Mon, 30 Nov 2026 23:13:15 GMT
CMD ["-M" "--repl"]
```

-	Layers:
	-	`sha256:093f53d0e9f641810a7485217f02bd22f1e2ef53f6967daec0ea023f2413dcba`  
		Last Modified: Tue, 24 Nov 2026 03:42:43 GMT  
		Size: 53.2 MB (53229845 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d7c30c8a12e652b50d08af9eadbbea1f1ecd112ba256a36170c94241906fa6e1`  
		Last Modified: Mon, 30 Nov 2026 23:01:26 GMT  
		Size: 157.6 MB (157596457 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:77030a250a73fe84c2ce1b6e77ce14ab95bf70f493dc934b21f6c4fc7659b509`  
		Last Modified: Mon, 30 Nov 2026 23:14:12 GMT  
		Size: 88.0 MB (88003824 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0efad14c21ec9f91fa3d3a41ad5c088d4ffd436abb820ee15164732688f6b3bb`  
		Last Modified: Mon, 30 Nov 2026 23:14:10 GMT  
		Size: 609.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a86dad7ecfec2f2525cc21ddcea76bdb548f84f2782546f1dc0201f8168c0e97`  
		Last Modified: Mon, 30 Nov 2026 23:14:10 GMT  
		Size: 895.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-21-tools-deps-1.12.7.1681-trixie` - unknown; unknown

```console
$ docker pull clojure@sha256:f056525fe02f7b1b37c9d3ba9b40bdeb9809089a5600d5ffb4acd93f748531f8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.5 MB (7496992 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:78c4f533abc2ba3b254edcec325ec6e1f7f4923afc1b482cf22f9e804575dff0`

```dockerfile
```

-	Layers:
	-	`sha256:7db9f17db8171cde8c924f8465dae644cc77627bebc386c3a9f085aa3eabcd36`  
		Last Modified: Mon, 30 Nov 2026 23:14:10 GMT  
		Size: 7.5 MB (7481036 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ebee568ce8960f33d2c3653592afdeb847c1fd3142f9a1be3de5ebab21acf37b`  
		Last Modified: Mon, 30 Nov 2026 23:14:09 GMT  
		Size: 16.0 KB (15956 bytes)  
		MIME: application/vnd.in-toto+json
