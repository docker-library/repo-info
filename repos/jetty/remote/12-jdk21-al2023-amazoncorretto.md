## `jetty:12-jdk21-al2023-amazoncorretto`

```console
$ docker pull jetty@sha256:4e85614a7229f899a52b5280b8ca29a21c17aea529689b69285a262778d0d34c
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `jetty:12-jdk21-al2023-amazoncorretto` - linux; amd64

```console
$ docker pull jetty@sha256:c1232065dee55654e4de8778f7112c16c67f931ec718d051fce43e9f2b785e02
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **304.0 MB (303974546 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ae4f5d954a7ef4472b8f44e5ce3de9ac4b310efb807437f7f8b83e4f16668938`
-	Entrypoint: `["\/docker-entrypoint.sh"]`
-	Default Command: `["java","-jar","\/usr\/local\/jetty\/start.jar"]`

```dockerfile
# Sat, 26 Dec 2026 23:04:55 GMT
COPY /rootfs/ / # buildkit
# Sat, 26 Dec 2026 23:04:55 GMT
CMD ["/bin/bash"]
# Sat, 26 Dec 2026 23:23:20 GMT
ARG version=21.0.13.1.2-1
# Sat, 26 Dec 2026 23:23:20 GMT
ARG resource_version=21.0.13.1.2
# Sat, 26 Dec 2026 23:23:20 GMT
ARG package_version=1
# Sat, 26 Dec 2026 23:23:20 GMT
# ARGS: version=21.0.13.1.2-1 resource_version=21.0.13.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-21-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-21-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 26 Dec 2026 23:23:20 GMT
ENV LANG=C.UTF-8
# Sat, 26 Dec 2026 23:23:20 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-21-amazon-corretto
# Sun, 27 Dec 2026 00:12:28 GMT
ENV JETTY_VERSION=12.1.16
# Sun, 27 Dec 2026 00:12:28 GMT
ENV JETTY_HOME=/usr/local/jetty
# Sun, 27 Dec 2026 00:12:28 GMT
ENV JETTY_BASE=/var/lib/jetty
# Sun, 27 Dec 2026 00:12:28 GMT
ENV TMPDIR=/tmp/jetty
# Sun, 27 Dec 2026 00:12:28 GMT
ENV PATH=/usr/local/jetty/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sun, 27 Dec 2026 00:12:28 GMT
ENV JETTY_TGZ_URL=https://repo1.maven.org/maven2/org/eclipse/jetty/jetty-home/12.1.16/jetty-home-12.1.16.tar.gz
# Sun, 27 Dec 2026 00:12:28 GMT
ENV JETTY_GPG_KEYS=AED5EE6C45D0FE8D5D1B164F27DED4BF6216DB8F 	2A684B57436A81FA8706B53C61C3351A438A3B7D 	5989BAF76217B843D66BE55B2D0E1FB8FE4B68B4 	B59B67FD7904984367F931800818D9D68FB67BAC 	BFBB21C246D7776836287A48A04E0C74ABB35FEA 	8B096546B1A8F02656B15D3B1677D141BCF3584D 	F254B35617DC255D9344BCFA873A8E86B4372146 	716EE302674CDBB2E660E1B44DB5EA09F2E3C800 	CD38A1DADA3413BE96DF547F3D146A4A1C58367E 	75DE085F73C1223260663C245663FB7A8FF7E348
# Sun, 27 Dec 2026 00:12:28 GMT
RUN set -xe ; 	mkdir -p $TMPDIR ; 	yum install -y shadow-utils tar xz gzip which && yum clean all ; 	command -v dnf && dnf swap -y gnupg2-minimal gnupg2-full && dnf clean all ; 	export GNUPGHOME=/jetty-keys ; 	mkdir -p "$GNUPGHOME" ; 	for key in $JETTY_GPG_KEYS; do 		gpg --batch --keyserver "hkps://keyserver.ubuntu.com" --recv-keys "$key"; 	done ; 	mkdir -p "$JETTY_HOME" ; 	cd $JETTY_HOME ; 	curl -SL "$JETTY_TGZ_URL" -o jetty.tar.gz ; 	curl -SL "$JETTY_TGZ_URL.asc" -o jetty.tar.gz.asc ; 	gpg --batch --verify jetty.tar.gz.asc jetty.tar.gz ; 	tar -xvf jetty.tar.gz --strip-components=1 ; 	sed -i '/jetty-logging/d' etc/jetty.conf ; 	mkdir -p "$JETTY_BASE" ; 	cd $JETTY_BASE ; 	case "$JETTY_VERSION" in 		"12."*) START_MODULES="server,http,ext,resources" ;; 		*) START_MODULES="server,http,deploy,ext,resources,jsp,jstl,websocket" ;; 	esac ; 	java -jar "$JETTY_HOME/start.jar" --create-startd 		--add-to-start="$START_MODULES" ; 	groupadd -r jetty && useradd -r -g jetty jetty ; 	chown -R jetty:jetty "$JETTY_HOME" "$JETTY_BASE" "$TMPDIR" ; 	usermod -d $JETTY_BASE jetty ; 	rm -rf /tmp/hsperfdata_root ; 	rm -fr $JETTY_HOME/jetty.tar.gz* ; 	rm -fr /jetty-keys $GNUPGHOME ; 	rm -rf /tmp/hsperfdata_root ; 	java -jar "$JETTY_HOME/start.jar" --list-config ; # buildkit
# Sun, 27 Dec 2026 00:12:28 GMT
WORKDIR /var/lib/jetty
# Sun, 27 Dec 2026 00:12:28 GMT
COPY docker-entrypoint.sh generate-jetty-start.sh / # buildkit
# Sun, 27 Dec 2026 00:12:28 GMT
USER jetty
# Sun, 27 Dec 2026 00:12:28 GMT
EXPOSE map[8080/tcp:{}]
# Sun, 27 Dec 2026 00:12:28 GMT
ENTRYPOINT ["/docker-entrypoint.sh"]
# Sun, 27 Dec 2026 00:12:28 GMT
CMD ["java" "-jar" "/usr/local/jetty/start.jar"]
```

-	Layers:
	-	`sha256:eec942b454286701589dac3735e1f5021c46c7af2c24c0116d5cc4fe98400ebc`  
		Last Modified: Sun, 20 Dec 2026 02:22:09 GMT  
		Size: 54.6 MB (54648153 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:48616990467cc6d698889d6ec77ac718b0fb63aeca2c579903a353f58abac2bf`  
		Last Modified: Sat, 26 Dec 2026 23:24:07 GMT  
		Size: 170.7 MB (170741689 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dead540c9cbc0a86859fc9311792f1f353c81c1167e134bfd7d2f47c5c2c382a`  
		Last Modified: Sun, 27 Dec 2026 00:13:12 GMT  
		Size: 78.6 MB (78582827 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f76ae7847a480c234f68fb8d9ee2673e2d685d6d29f50f33d8914e8246be06b1`  
		Last Modified: Sun, 27 Dec 2026 00:13:10 GMT  
		Size: 1.8 KB (1845 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `jetty:12-jdk21-al2023-amazoncorretto` - unknown; unknown

```console
$ docker pull jetty@sha256:861c7f4b90071e6c3b16dc770240b292989a75341578fdcf67fefe986a809d9a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **8.9 MB (8924933 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:72b56011e13f193fbac06b09aaa52cda68b6c7f5884408d3a85b8df1ac989554`

```dockerfile
```

-	Layers:
	-	`sha256:e275906014aa18d7f41d218c29a2218f3918a58cd2e4f89ba12568c5ab7e62f1`  
		Last Modified: Sun, 27 Dec 2026 00:13:10 GMT  
		Size: 8.9 MB (8906232 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8eda68f3c241d31f584ab7c2a62859645f22ac01c6ea40c403a6f563008d5994`  
		Last Modified: Sun, 27 Dec 2026 00:13:10 GMT  
		Size: 18.7 KB (18701 bytes)  
		MIME: application/vnd.in-toto+json

### `jetty:12-jdk21-al2023-amazoncorretto` - linux; arm64 variant v8

```console
$ docker pull jetty@sha256:286261aa6c46f659ddee4ed2f300fe255295da3ca068bad32023c9e5e95e65f4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **301.1 MB (301061539 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:81194719fc114e863b07cc5ee80c4489af54b13a706aafaa94c81a51f5a8f87b`
-	Entrypoint: `["\/docker-entrypoint.sh"]`
-	Default Command: `["java","-jar","\/usr\/local\/jetty\/start.jar"]`

```dockerfile
# Sat, 26 Dec 2026 23:07:12 GMT
COPY /rootfs/ / # buildkit
# Sat, 26 Dec 2026 23:07:12 GMT
CMD ["/bin/bash"]
# Sat, 26 Dec 2026 23:30:05 GMT
ARG version=21.0.13.1.2-1
# Sat, 26 Dec 2026 23:30:05 GMT
ARG resource_version=21.0.13.1.2
# Sat, 26 Dec 2026 23:30:05 GMT
ARG package_version=1
# Sat, 26 Dec 2026 23:30:05 GMT
# ARGS: version=21.0.13.1.2-1 resource_version=21.0.13.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-21-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-21-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 26 Dec 2026 23:30:05 GMT
ENV LANG=C.UTF-8
# Sat, 26 Dec 2026 23:30:05 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-21-amazon-corretto
# Sun, 27 Dec 2026 00:12:40 GMT
ENV JETTY_VERSION=12.1.16
# Sun, 27 Dec 2026 00:12:40 GMT
ENV JETTY_HOME=/usr/local/jetty
# Sun, 27 Dec 2026 00:12:40 GMT
ENV JETTY_BASE=/var/lib/jetty
# Sun, 27 Dec 2026 00:12:40 GMT
ENV TMPDIR=/tmp/jetty
# Sun, 27 Dec 2026 00:12:40 GMT
ENV PATH=/usr/local/jetty/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sun, 27 Dec 2026 00:12:40 GMT
ENV JETTY_TGZ_URL=https://repo1.maven.org/maven2/org/eclipse/jetty/jetty-home/12.1.16/jetty-home-12.1.16.tar.gz
# Sun, 27 Dec 2026 00:12:40 GMT
ENV JETTY_GPG_KEYS=AED5EE6C45D0FE8D5D1B164F27DED4BF6216DB8F 	2A684B57436A81FA8706B53C61C3351A438A3B7D 	5989BAF76217B843D66BE55B2D0E1FB8FE4B68B4 	B59B67FD7904984367F931800818D9D68FB67BAC 	BFBB21C246D7776836287A48A04E0C74ABB35FEA 	8B096546B1A8F02656B15D3B1677D141BCF3584D 	F254B35617DC255D9344BCFA873A8E86B4372146 	716EE302674CDBB2E660E1B44DB5EA09F2E3C800 	CD38A1DADA3413BE96DF547F3D146A4A1C58367E 	75DE085F73C1223260663C245663FB7A8FF7E348
# Sun, 27 Dec 2026 00:12:40 GMT
RUN set -xe ; 	mkdir -p $TMPDIR ; 	yum install -y shadow-utils tar xz gzip which && yum clean all ; 	command -v dnf && dnf swap -y gnupg2-minimal gnupg2-full && dnf clean all ; 	export GNUPGHOME=/jetty-keys ; 	mkdir -p "$GNUPGHOME" ; 	for key in $JETTY_GPG_KEYS; do 		gpg --batch --keyserver "hkps://keyserver.ubuntu.com" --recv-keys "$key"; 	done ; 	mkdir -p "$JETTY_HOME" ; 	cd $JETTY_HOME ; 	curl -SL "$JETTY_TGZ_URL" -o jetty.tar.gz ; 	curl -SL "$JETTY_TGZ_URL.asc" -o jetty.tar.gz.asc ; 	gpg --batch --verify jetty.tar.gz.asc jetty.tar.gz ; 	tar -xvf jetty.tar.gz --strip-components=1 ; 	sed -i '/jetty-logging/d' etc/jetty.conf ; 	mkdir -p "$JETTY_BASE" ; 	cd $JETTY_BASE ; 	case "$JETTY_VERSION" in 		"12."*) START_MODULES="server,http,ext,resources" ;; 		*) START_MODULES="server,http,deploy,ext,resources,jsp,jstl,websocket" ;; 	esac ; 	java -jar "$JETTY_HOME/start.jar" --create-startd 		--add-to-start="$START_MODULES" ; 	groupadd -r jetty && useradd -r -g jetty jetty ; 	chown -R jetty:jetty "$JETTY_HOME" "$JETTY_BASE" "$TMPDIR" ; 	usermod -d $JETTY_BASE jetty ; 	rm -rf /tmp/hsperfdata_root ; 	rm -fr $JETTY_HOME/jetty.tar.gz* ; 	rm -fr /jetty-keys $GNUPGHOME ; 	rm -rf /tmp/hsperfdata_root ; 	java -jar "$JETTY_HOME/start.jar" --list-config ; # buildkit
# Sun, 27 Dec 2026 00:12:40 GMT
WORKDIR /var/lib/jetty
# Sun, 27 Dec 2026 00:12:40 GMT
COPY docker-entrypoint.sh generate-jetty-start.sh / # buildkit
# Sun, 27 Dec 2026 00:12:40 GMT
USER jetty
# Sun, 27 Dec 2026 00:12:40 GMT
EXPOSE map[8080/tcp:{}]
# Sun, 27 Dec 2026 00:12:40 GMT
ENTRYPOINT ["/docker-entrypoint.sh"]
# Sun, 27 Dec 2026 00:12:40 GMT
CMD ["java" "-jar" "/usr/local/jetty/start.jar"]
```

-	Layers:
	-	`sha256:d0937867755f7d1ccdb57de32bd31f652e79822c8234f0119b59bf4560549fe7`  
		Last Modified: Sun, 20 Dec 2026 02:22:09 GMT  
		Size: 53.5 MB (53511626 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a842576ac122ee0f25b30bb7b1415fcb6786ecd42fb96a3946cfd2ac76f5e426`  
		Last Modified: Sat, 26 Dec 2026 23:31:07 GMT  
		Size: 169.0 MB (169032562 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fba943b46c3c838af7adfb7ecea939ef93387cf293aae8e0a882a81b9a1e4c7f`  
		Last Modified: Sun, 27 Dec 2026 00:13:25 GMT  
		Size: 78.5 MB (78515475 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a3bbbf1b74e65d47be9b8bc004a06e327559533ed016b76c535aa7a502c10101`  
		Last Modified: Sun, 27 Dec 2026 00:13:23 GMT  
		Size: 1.8 KB (1844 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `jetty:12-jdk21-al2023-amazoncorretto` - unknown; unknown

```console
$ docker pull jetty@sha256:9fc1e3d781d5cf35589a69888ee0c5044b3cc2ab55e7659e553091b3b0a5fda7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **8.9 MB (8924031 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fc0e5a4bb474cff74562c2c29d83b431c2cf202933b8ee0b90dd9764a5b6c3a6`

```dockerfile
```

-	Layers:
	-	`sha256:f06323222838b126ec5f1c8a4750dd03b854e940f72848402ea2b399ec6806e4`  
		Last Modified: Sun, 27 Dec 2026 00:13:23 GMT  
		Size: 8.9 MB (8905202 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:57343173417d26dd9efc42678aa5fddf2b114edd72f9c7394acebef83a7f7d96`  
		Last Modified: Sun, 27 Dec 2026 00:13:22 GMT  
		Size: 18.8 KB (18829 bytes)  
		MIME: application/vnd.in-toto+json
