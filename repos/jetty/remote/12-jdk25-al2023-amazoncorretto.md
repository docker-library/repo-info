## `jetty:12-jdk25-al2023-amazoncorretto`

```console
$ docker pull jetty@sha256:120ccf35c9e91c3063a602869c8bed84e45c38d8360d8a6574e8008559515fcb
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `jetty:12-jdk25-al2023-amazoncorretto` - linux; amd64

```console
$ docker pull jetty@sha256:f24991a89a89e71a51f537f52a8b2aee84b3c42aa6c1e231d7bae99d6b146f42
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **322.9 MB (322850528 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:af8e783663e49a2eb6346c2cd7d17ccb32e7f08a74d257fca591353eb30d9128`
-	Entrypoint: `["\/docker-entrypoint.sh"]`
-	Default Command: `["java","-jar","\/usr\/local\/jetty\/start.jar"]`

```dockerfile
# Wed, 16 Dec 2026 02:11:31 GMT
COPY /rootfs/ / # buildkit
# Wed, 16 Dec 2026 02:11:31 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 03:24:41 GMT
ARG version=25.0.5.1.2-1
# Wed, 16 Dec 2026 03:24:41 GMT
ARG resource_version=25.0.5.1.2
# Wed, 16 Dec 2026 03:24:41 GMT
ARG package_version=1
# Wed, 16 Dec 2026 03:24:41 GMT
# ARGS: version=25.0.5.1.2-1 resource_version=25.0.5.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-25-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-25-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 16 Dec 2026 03:24:41 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 03:24:41 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-25-amazon-corretto
# Wed, 16 Dec 2026 04:37:57 GMT
ENV JETTY_VERSION=12.1.16
# Wed, 16 Dec 2026 04:37:57 GMT
ENV JETTY_HOME=/usr/local/jetty
# Wed, 16 Dec 2026 04:37:57 GMT
ENV JETTY_BASE=/var/lib/jetty
# Wed, 16 Dec 2026 04:37:57 GMT
ENV TMPDIR=/tmp/jetty
# Wed, 16 Dec 2026 04:37:57 GMT
ENV PATH=/usr/local/jetty/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 16 Dec 2026 04:37:57 GMT
ENV JETTY_TGZ_URL=https://repo1.maven.org/maven2/org/eclipse/jetty/jetty-home/12.1.16/jetty-home-12.1.16.tar.gz
# Wed, 16 Dec 2026 04:37:57 GMT
ENV JETTY_GPG_KEYS=AED5EE6C45D0FE8D5D1B164F27DED4BF6216DB8F 	2A684B57436A81FA8706B53C61C3351A438A3B7D 	5989BAF76217B843D66BE55B2D0E1FB8FE4B68B4 	B59B67FD7904984367F931800818D9D68FB67BAC 	BFBB21C246D7776836287A48A04E0C74ABB35FEA 	8B096546B1A8F02656B15D3B1677D141BCF3584D 	F254B35617DC255D9344BCFA873A8E86B4372146 	716EE302674CDBB2E660E1B44DB5EA09F2E3C800 	CD38A1DADA3413BE96DF547F3D146A4A1C58367E 	75DE085F73C1223260663C245663FB7A8FF7E348
# Wed, 16 Dec 2026 04:37:57 GMT
RUN set -xe ; 	mkdir -p $TMPDIR ; 	yum install -y shadow-utils tar xz gzip which && yum clean all ; 	command -v dnf && dnf swap -y gnupg2-minimal gnupg2-full && dnf clean all ; 	export GNUPGHOME=/jetty-keys ; 	mkdir -p "$GNUPGHOME" ; 	for key in $JETTY_GPG_KEYS; do 		gpg --batch --keyserver "hkps://keyserver.ubuntu.com" --recv-keys "$key"; 	done ; 	mkdir -p "$JETTY_HOME" ; 	cd $JETTY_HOME ; 	curl -SL "$JETTY_TGZ_URL" -o jetty.tar.gz ; 	curl -SL "$JETTY_TGZ_URL.asc" -o jetty.tar.gz.asc ; 	gpg --batch --verify jetty.tar.gz.asc jetty.tar.gz ; 	tar -xvf jetty.tar.gz --strip-components=1 ; 	sed -i '/jetty-logging/d' etc/jetty.conf ; 	mkdir -p "$JETTY_BASE" ; 	cd $JETTY_BASE ; 	case "$JETTY_VERSION" in 		"12."*) START_MODULES="server,http,ext,resources" ;; 		*) START_MODULES="server,http,deploy,ext,resources,jsp,jstl,websocket" ;; 	esac ; 	java -jar "$JETTY_HOME/start.jar" --create-startd 		--add-to-start="$START_MODULES" ; 	groupadd -r jetty && useradd -r -g jetty jetty ; 	chown -R jetty:jetty "$JETTY_HOME" "$JETTY_BASE" "$TMPDIR" ; 	usermod -d $JETTY_BASE jetty ; 	rm -rf /tmp/hsperfdata_root ; 	rm -fr $JETTY_HOME/jetty.tar.gz* ; 	rm -fr /jetty-keys $GNUPGHOME ; 	rm -rf /tmp/hsperfdata_root ; 	java -jar "$JETTY_HOME/start.jar" --list-config ; # buildkit
# Wed, 16 Dec 2026 04:37:57 GMT
WORKDIR /var/lib/jetty
# Wed, 16 Dec 2026 04:37:57 GMT
COPY docker-entrypoint.sh generate-jetty-start.sh / # buildkit
# Wed, 16 Dec 2026 04:37:57 GMT
USER jetty
# Wed, 16 Dec 2026 04:37:57 GMT
EXPOSE map[8080/tcp:{}]
# Wed, 16 Dec 2026 04:37:57 GMT
ENTRYPOINT ["/docker-entrypoint.sh"]
# Wed, 16 Dec 2026 04:37:57 GMT
CMD ["java" "-jar" "/usr/local/jetty/start.jar"]
```

-	Layers:
	-	`sha256:a7caf38424348cf245e3eb239b4cd9aa80cb046ecc56de494cc9790864795cfe`  
		Last Modified: Thu, 10 Dec 2026 00:07:06 GMT  
		Size: 54.6 MB (54623891 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c48fc54c6ef41c3b437afa4a01b50514871ac39cfc48673b7b0d7efc9313fa1d`  
		Last Modified: Wed, 16 Dec 2026 03:25:33 GMT  
		Size: 189.6 MB (189647902 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:262c282565422fa4154cdfcd65c73aed0fd0d3f8df64302f05e5cabe4c6a7413`  
		Last Modified: Wed, 16 Dec 2026 04:38:42 GMT  
		Size: 78.6 MB (78576859 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:73190236b52976953a11355cdc074c8e5ab3bc48a51c760937e2cc6c14376915`  
		Last Modified: Wed, 16 Dec 2026 04:38:40 GMT  
		Size: 1.8 KB (1844 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `jetty:12-jdk25-al2023-amazoncorretto` - unknown; unknown

```console
$ docker pull jetty@sha256:498dc365eb0edcf5509ddefdc78c294c2a5de9b10ad489cea110c07df4403f56
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **8.9 MB (8940441 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:834c044f99bafd7226ddfad6f237db2ad9ef9206e97bdbd1d428ed3c9b6cc0b0`

```dockerfile
```

-	Layers:
	-	`sha256:5d69924c0e65f82a65f459581220fb92e3cecc5ba059698c4f29f1c268e13c5d`  
		Last Modified: Wed, 16 Dec 2026 04:38:41 GMT  
		Size: 8.9 MB (8919763 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:549a0a0a89a76bbf0a3b875ba53c6a7cc10f92e609e6cf6676ee2a9249762b10`  
		Last Modified: Wed, 16 Dec 2026 04:38:40 GMT  
		Size: 20.7 KB (20678 bytes)  
		MIME: application/vnd.in-toto+json

### `jetty:12-jdk25-al2023-amazoncorretto` - linux; arm64 variant v8

```console
$ docker pull jetty@sha256:bed0fd10af21cb992a9ae1e24d60a5f1af081693bc5c73cade4362506688c26d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **319.5 MB (319541997 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d633dc850cd22e561c5858220fdd5972d69222b6d77a820d24ba8e067c529596`
-	Entrypoint: `["\/docker-entrypoint.sh"]`
-	Default Command: `["java","-jar","\/usr\/local\/jetty\/start.jar"]`

```dockerfile
# Wed, 16 Dec 2026 02:11:27 GMT
COPY /rootfs/ / # buildkit
# Wed, 16 Dec 2026 02:11:27 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 03:53:09 GMT
ARG version=25.0.5.1.2-1
# Wed, 16 Dec 2026 03:53:09 GMT
ARG resource_version=25.0.5.1.2
# Wed, 16 Dec 2026 03:53:09 GMT
ARG package_version=1
# Wed, 16 Dec 2026 03:53:09 GMT
# ARGS: version=25.0.5.1.2-1 resource_version=25.0.5.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-25-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-25-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 16 Dec 2026 03:53:09 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 03:53:09 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-25-amazon-corretto
# Wed, 16 Dec 2026 04:57:06 GMT
ENV JETTY_VERSION=12.1.16
# Wed, 16 Dec 2026 04:57:06 GMT
ENV JETTY_HOME=/usr/local/jetty
# Wed, 16 Dec 2026 04:57:06 GMT
ENV JETTY_BASE=/var/lib/jetty
# Wed, 16 Dec 2026 04:57:06 GMT
ENV TMPDIR=/tmp/jetty
# Wed, 16 Dec 2026 04:57:06 GMT
ENV PATH=/usr/local/jetty/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 16 Dec 2026 04:57:06 GMT
ENV JETTY_TGZ_URL=https://repo1.maven.org/maven2/org/eclipse/jetty/jetty-home/12.1.16/jetty-home-12.1.16.tar.gz
# Wed, 16 Dec 2026 04:57:06 GMT
ENV JETTY_GPG_KEYS=AED5EE6C45D0FE8D5D1B164F27DED4BF6216DB8F 	2A684B57436A81FA8706B53C61C3351A438A3B7D 	5989BAF76217B843D66BE55B2D0E1FB8FE4B68B4 	B59B67FD7904984367F931800818D9D68FB67BAC 	BFBB21C246D7776836287A48A04E0C74ABB35FEA 	8B096546B1A8F02656B15D3B1677D141BCF3584D 	F254B35617DC255D9344BCFA873A8E86B4372146 	716EE302674CDBB2E660E1B44DB5EA09F2E3C800 	CD38A1DADA3413BE96DF547F3D146A4A1C58367E 	75DE085F73C1223260663C245663FB7A8FF7E348
# Wed, 16 Dec 2026 04:57:06 GMT
RUN set -xe ; 	mkdir -p $TMPDIR ; 	yum install -y shadow-utils tar xz gzip which && yum clean all ; 	command -v dnf && dnf swap -y gnupg2-minimal gnupg2-full && dnf clean all ; 	export GNUPGHOME=/jetty-keys ; 	mkdir -p "$GNUPGHOME" ; 	for key in $JETTY_GPG_KEYS; do 		gpg --batch --keyserver "hkps://keyserver.ubuntu.com" --recv-keys "$key"; 	done ; 	mkdir -p "$JETTY_HOME" ; 	cd $JETTY_HOME ; 	curl -SL "$JETTY_TGZ_URL" -o jetty.tar.gz ; 	curl -SL "$JETTY_TGZ_URL.asc" -o jetty.tar.gz.asc ; 	gpg --batch --verify jetty.tar.gz.asc jetty.tar.gz ; 	tar -xvf jetty.tar.gz --strip-components=1 ; 	sed -i '/jetty-logging/d' etc/jetty.conf ; 	mkdir -p "$JETTY_BASE" ; 	cd $JETTY_BASE ; 	case "$JETTY_VERSION" in 		"12."*) START_MODULES="server,http,ext,resources" ;; 		*) START_MODULES="server,http,deploy,ext,resources,jsp,jstl,websocket" ;; 	esac ; 	java -jar "$JETTY_HOME/start.jar" --create-startd 		--add-to-start="$START_MODULES" ; 	groupadd -r jetty && useradd -r -g jetty jetty ; 	chown -R jetty:jetty "$JETTY_HOME" "$JETTY_BASE" "$TMPDIR" ; 	usermod -d $JETTY_BASE jetty ; 	rm -rf /tmp/hsperfdata_root ; 	rm -fr $JETTY_HOME/jetty.tar.gz* ; 	rm -fr /jetty-keys $GNUPGHOME ; 	rm -rf /tmp/hsperfdata_root ; 	java -jar "$JETTY_HOME/start.jar" --list-config ; # buildkit
# Wed, 16 Dec 2026 04:57:06 GMT
WORKDIR /var/lib/jetty
# Wed, 16 Dec 2026 04:57:06 GMT
COPY docker-entrypoint.sh generate-jetty-start.sh / # buildkit
# Wed, 16 Dec 2026 04:57:06 GMT
USER jetty
# Wed, 16 Dec 2026 04:57:06 GMT
EXPOSE map[8080/tcp:{}]
# Wed, 16 Dec 2026 04:57:06 GMT
ENTRYPOINT ["/docker-entrypoint.sh"]
# Wed, 16 Dec 2026 04:57:06 GMT
CMD ["java" "-jar" "/usr/local/jetty/start.jar"]
```

-	Layers:
	-	`sha256:00016ca5cecd76d13bbe45e08bca94fa0a7be70b29a34441c17287d12f60e84a`  
		Last Modified: Thu, 10 Dec 2026 01:06:54 GMT  
		Size: 53.5 MB (53487794 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d3be8a58dcf13deaab799ae0c9f2592e4ea1e5b56da16c9b489ef164bfb51054`  
		Last Modified: Wed, 16 Dec 2026 03:54:02 GMT  
		Size: 187.5 MB (187535212 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:007a7b5d12f19b71881080026cf1e6bad6a8b71d2972a976b3a724a58c0b66eb`  
		Last Modified: Wed, 16 Dec 2026 04:57:57 GMT  
		Size: 78.5 MB (78517115 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4b378e16a7aa647ac92cc5cb4426efba5b2b52b4243d678666f7c5931b509beb`  
		Last Modified: Wed, 16 Dec 2026 04:57:55 GMT  
		Size: 1.8 KB (1844 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `jetty:12-jdk25-al2023-amazoncorretto` - unknown; unknown

```console
$ docker pull jetty@sha256:7b5048306b1cb02e14797347a3a447ee75a9e85e9c8c493e8b5d2e5265242199
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **8.9 MB (8939695 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:576d89c8442f5b950e9610cbc2404ac979f2dbde74c7fa9c4d922d01ed158fcb`

```dockerfile
```

-	Layers:
	-	`sha256:cce292f3f04318d8f16118dc46074898a4e81953dbb1789e9de074089fe647bf`  
		Last Modified: Wed, 16 Dec 2026 04:57:55 GMT  
		Size: 8.9 MB (8918816 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d04375f8bb574ca4340c6083f8143e6b720831e717a8235dceb53097de8400d7`  
		Last Modified: Wed, 16 Dec 2026 04:57:54 GMT  
		Size: 20.9 KB (20879 bytes)  
		MIME: application/vnd.in-toto+json
