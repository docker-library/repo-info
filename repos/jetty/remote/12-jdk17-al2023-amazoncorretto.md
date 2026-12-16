## `jetty:12-jdk17-al2023-amazoncorretto`

```console
$ docker pull jetty@sha256:f33af7562e3e2899425f31d85116d7d056f51eec8022e4dbab015d1e62664121
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `jetty:12-jdk17-al2023-amazoncorretto` - linux; amd64

```console
$ docker pull jetty@sha256:c5b619d83c30e8bdaae14e6cabef96f902de3b1f33f16dee80e0134bb3ee0955
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **290.6 MB (290631717 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:623d495d3c244dcd20b4853555446f7d8a1a2cbfb8d34b5e3271e9b3fee71cb8`
-	Entrypoint: `["\/docker-entrypoint.sh"]`
-	Default Command: `["java","-jar","\/usr\/local\/jetty\/start.jar"]`

```dockerfile
# Wed, 16 Dec 2026 02:11:31 GMT
COPY /rootfs/ / # buildkit
# Wed, 16 Dec 2026 02:11:31 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 03:20:29 GMT
ARG version=17.0.21.1.2-1
# Wed, 16 Dec 2026 03:20:29 GMT
ARG resource_version=17.0.21.1.2
# Wed, 16 Dec 2026 03:20:29 GMT
ARG package_version=1
# Wed, 16 Dec 2026 03:20:29 GMT
# ARGS: version=17.0.21.1.2-1 resource_version=17.0.21.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-17-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-17-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 16 Dec 2026 03:20:29 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 03:20:29 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
# Wed, 16 Dec 2026 04:38:09 GMT
ENV JETTY_VERSION=12.1.16
# Wed, 16 Dec 2026 04:38:09 GMT
ENV JETTY_HOME=/usr/local/jetty
# Wed, 16 Dec 2026 04:38:09 GMT
ENV JETTY_BASE=/var/lib/jetty
# Wed, 16 Dec 2026 04:38:09 GMT
ENV TMPDIR=/tmp/jetty
# Wed, 16 Dec 2026 04:38:09 GMT
ENV PATH=/usr/local/jetty/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 16 Dec 2026 04:38:09 GMT
ENV JETTY_TGZ_URL=https://repo1.maven.org/maven2/org/eclipse/jetty/jetty-home/12.1.16/jetty-home-12.1.16.tar.gz
# Wed, 16 Dec 2026 04:38:09 GMT
ENV JETTY_GPG_KEYS=AED5EE6C45D0FE8D5D1B164F27DED4BF6216DB8F 	2A684B57436A81FA8706B53C61C3351A438A3B7D 	5989BAF76217B843D66BE55B2D0E1FB8FE4B68B4 	B59B67FD7904984367F931800818D9D68FB67BAC 	BFBB21C246D7776836287A48A04E0C74ABB35FEA 	8B096546B1A8F02656B15D3B1677D141BCF3584D 	F254B35617DC255D9344BCFA873A8E86B4372146 	716EE302674CDBB2E660E1B44DB5EA09F2E3C800 	CD38A1DADA3413BE96DF547F3D146A4A1C58367E 	75DE085F73C1223260663C245663FB7A8FF7E348
# Wed, 16 Dec 2026 04:38:09 GMT
RUN set -xe ; 	mkdir -p $TMPDIR ; 	yum install -y shadow-utils tar xz gzip which && yum clean all ; 	command -v dnf && dnf swap -y gnupg2-minimal gnupg2-full && dnf clean all ; 	export GNUPGHOME=/jetty-keys ; 	mkdir -p "$GNUPGHOME" ; 	for key in $JETTY_GPG_KEYS; do 		gpg --batch --keyserver "hkps://keyserver.ubuntu.com" --recv-keys "$key"; 	done ; 	mkdir -p "$JETTY_HOME" ; 	cd $JETTY_HOME ; 	curl -SL "$JETTY_TGZ_URL" -o jetty.tar.gz ; 	curl -SL "$JETTY_TGZ_URL.asc" -o jetty.tar.gz.asc ; 	gpg --batch --verify jetty.tar.gz.asc jetty.tar.gz ; 	tar -xvf jetty.tar.gz --strip-components=1 ; 	sed -i '/jetty-logging/d' etc/jetty.conf ; 	mkdir -p "$JETTY_BASE" ; 	cd $JETTY_BASE ; 	case "$JETTY_VERSION" in 		"12."*) START_MODULES="server,http,ext,resources" ;; 		*) START_MODULES="server,http,deploy,ext,resources,jsp,jstl,websocket" ;; 	esac ; 	java -jar "$JETTY_HOME/start.jar" --create-startd 		--add-to-start="$START_MODULES" ; 	groupadd -r jetty && useradd -r -g jetty jetty ; 	chown -R jetty:jetty "$JETTY_HOME" "$JETTY_BASE" "$TMPDIR" ; 	usermod -d $JETTY_BASE jetty ; 	rm -rf /tmp/hsperfdata_root ; 	rm -fr $JETTY_HOME/jetty.tar.gz* ; 	rm -fr /jetty-keys $GNUPGHOME ; 	rm -rf /tmp/hsperfdata_root ; 	java -jar "$JETTY_HOME/start.jar" --list-config ; # buildkit
# Wed, 16 Dec 2026 04:38:09 GMT
WORKDIR /var/lib/jetty
# Wed, 16 Dec 2026 04:38:09 GMT
COPY docker-entrypoint.sh generate-jetty-start.sh / # buildkit
# Wed, 16 Dec 2026 04:38:09 GMT
USER jetty
# Wed, 16 Dec 2026 04:38:09 GMT
EXPOSE map[8080/tcp:{}]
# Wed, 16 Dec 2026 04:38:09 GMT
ENTRYPOINT ["/docker-entrypoint.sh"]
# Wed, 16 Dec 2026 04:38:09 GMT
CMD ["java" "-jar" "/usr/local/jetty/start.jar"]
```

-	Layers:
	-	`sha256:a7caf38424348cf245e3eb239b4cd9aa80cb046ecc56de494cc9790864795cfe`  
		Last Modified: Thu, 10 Dec 2026 00:07:06 GMT  
		Size: 54.6 MB (54623891 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e5009b06f7412f092e906c4bd0654f5630dab6ecbe34ff3f43c659da19ea2c41`  
		Last Modified: Wed, 16 Dec 2026 03:21:18 GMT  
		Size: 157.4 MB (157428727 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9aeaf6efa290f57850eab029ad05e83ab97d8161b55c14f2bbf0518253b2afc9`  
		Last Modified: Wed, 16 Dec 2026 04:38:50 GMT  
		Size: 78.6 MB (78577223 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4ed818fb54584034b799846ac5da2ea927334b2522e1c2c6a0d2d2aeab707516`  
		Last Modified: Wed, 16 Dec 2026 04:38:48 GMT  
		Size: 1.8 KB (1844 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `jetty:12-jdk17-al2023-amazoncorretto` - unknown; unknown

```console
$ docker pull jetty@sha256:2cd61ace9382d901e5db3485025d36d182d634436aa003dc28b104099a8239bc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **8.9 MB (8922505 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a40f305c235937ac1066d065f38a17bbe78dd2a302f85707acc3702883cc48ee`

```dockerfile
```

-	Layers:
	-	`sha256:89f4d3bdfe17db5d309ec08da6df324fdea7241bd00802b6f4ee3ede3749ee54`  
		Last Modified: Wed, 16 Dec 2026 04:38:48 GMT  
		Size: 8.9 MB (8903804 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f8d85e3df136e9e3ed6ef963922931ed67662adb1d3e5ff105018c6fb425e94f`  
		Last Modified: Wed, 16 Dec 2026 04:38:47 GMT  
		Size: 18.7 KB (18701 bytes)  
		MIME: application/vnd.in-toto+json

### `jetty:12-jdk17-al2023-amazoncorretto` - linux; arm64 variant v8

```console
$ docker pull jetty@sha256:b88d4de4070ea6871083fa98cf1757ff3ba5a4c7f57133528a227aab99bc34d3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **288.3 MB (288292232 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5408e47f289ecc744ac1ea439cef493dffa1c222d32173f414b41c8aaaa4f89b`
-	Entrypoint: `["\/docker-entrypoint.sh"]`
-	Default Command: `["java","-jar","\/usr\/local\/jetty\/start.jar"]`

```dockerfile
# Wed, 16 Dec 2026 02:11:27 GMT
COPY /rootfs/ / # buildkit
# Wed, 16 Dec 2026 02:11:27 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 03:47:58 GMT
ARG version=17.0.21.1.2-1
# Wed, 16 Dec 2026 03:47:58 GMT
ARG resource_version=17.0.21.1.2
# Wed, 16 Dec 2026 03:47:58 GMT
ARG package_version=1
# Wed, 16 Dec 2026 03:47:58 GMT
# ARGS: version=17.0.21.1.2-1 resource_version=17.0.21.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-17-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-17-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 16 Dec 2026 03:47:58 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 03:47:58 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
# Wed, 16 Dec 2026 04:58:53 GMT
ENV JETTY_VERSION=12.1.16
# Wed, 16 Dec 2026 04:58:53 GMT
ENV JETTY_HOME=/usr/local/jetty
# Wed, 16 Dec 2026 04:58:53 GMT
ENV JETTY_BASE=/var/lib/jetty
# Wed, 16 Dec 2026 04:58:53 GMT
ENV TMPDIR=/tmp/jetty
# Wed, 16 Dec 2026 04:58:53 GMT
ENV PATH=/usr/local/jetty/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 16 Dec 2026 04:58:53 GMT
ENV JETTY_TGZ_URL=https://repo1.maven.org/maven2/org/eclipse/jetty/jetty-home/12.1.16/jetty-home-12.1.16.tar.gz
# Wed, 16 Dec 2026 04:58:53 GMT
ENV JETTY_GPG_KEYS=AED5EE6C45D0FE8D5D1B164F27DED4BF6216DB8F 	2A684B57436A81FA8706B53C61C3351A438A3B7D 	5989BAF76217B843D66BE55B2D0E1FB8FE4B68B4 	B59B67FD7904984367F931800818D9D68FB67BAC 	BFBB21C246D7776836287A48A04E0C74ABB35FEA 	8B096546B1A8F02656B15D3B1677D141BCF3584D 	F254B35617DC255D9344BCFA873A8E86B4372146 	716EE302674CDBB2E660E1B44DB5EA09F2E3C800 	CD38A1DADA3413BE96DF547F3D146A4A1C58367E 	75DE085F73C1223260663C245663FB7A8FF7E348
# Wed, 16 Dec 2026 04:58:53 GMT
RUN set -xe ; 	mkdir -p $TMPDIR ; 	yum install -y shadow-utils tar xz gzip which && yum clean all ; 	command -v dnf && dnf swap -y gnupg2-minimal gnupg2-full && dnf clean all ; 	export GNUPGHOME=/jetty-keys ; 	mkdir -p "$GNUPGHOME" ; 	for key in $JETTY_GPG_KEYS; do 		gpg --batch --keyserver "hkps://keyserver.ubuntu.com" --recv-keys "$key"; 	done ; 	mkdir -p "$JETTY_HOME" ; 	cd $JETTY_HOME ; 	curl -SL "$JETTY_TGZ_URL" -o jetty.tar.gz ; 	curl -SL "$JETTY_TGZ_URL.asc" -o jetty.tar.gz.asc ; 	gpg --batch --verify jetty.tar.gz.asc jetty.tar.gz ; 	tar -xvf jetty.tar.gz --strip-components=1 ; 	sed -i '/jetty-logging/d' etc/jetty.conf ; 	mkdir -p "$JETTY_BASE" ; 	cd $JETTY_BASE ; 	case "$JETTY_VERSION" in 		"12."*) START_MODULES="server,http,ext,resources" ;; 		*) START_MODULES="server,http,deploy,ext,resources,jsp,jstl,websocket" ;; 	esac ; 	java -jar "$JETTY_HOME/start.jar" --create-startd 		--add-to-start="$START_MODULES" ; 	groupadd -r jetty && useradd -r -g jetty jetty ; 	chown -R jetty:jetty "$JETTY_HOME" "$JETTY_BASE" "$TMPDIR" ; 	usermod -d $JETTY_BASE jetty ; 	rm -rf /tmp/hsperfdata_root ; 	rm -fr $JETTY_HOME/jetty.tar.gz* ; 	rm -fr /jetty-keys $GNUPGHOME ; 	rm -rf /tmp/hsperfdata_root ; 	java -jar "$JETTY_HOME/start.jar" --list-config ; # buildkit
# Wed, 16 Dec 2026 04:58:53 GMT
WORKDIR /var/lib/jetty
# Wed, 16 Dec 2026 04:58:53 GMT
COPY docker-entrypoint.sh generate-jetty-start.sh / # buildkit
# Wed, 16 Dec 2026 04:58:53 GMT
USER jetty
# Wed, 16 Dec 2026 04:58:53 GMT
EXPOSE map[8080/tcp:{}]
# Wed, 16 Dec 2026 04:58:53 GMT
ENTRYPOINT ["/docker-entrypoint.sh"]
# Wed, 16 Dec 2026 04:58:53 GMT
CMD ["java" "-jar" "/usr/local/jetty/start.jar"]
```

-	Layers:
	-	`sha256:00016ca5cecd76d13bbe45e08bca94fa0a7be70b29a34441c17287d12f60e84a`  
		Last Modified: Thu, 10 Dec 2026 01:06:54 GMT  
		Size: 53.5 MB (53487794 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4b5990ced06b50d2a31b8ac114055219071d7befd8c3af79a341a3172b755b9b`  
		Last Modified: Wed, 16 Dec 2026 03:48:48 GMT  
		Size: 156.3 MB (156292760 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:abba5c81e0ec7b2eb7b6f644d1f3073d426e2f18d167d4ea36c01f5bbe9422d0`  
		Last Modified: Wed, 16 Dec 2026 04:59:56 GMT  
		Size: 78.5 MB (78509802 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:24aa2fffe64c718ca13151d1d751bbc68d0c1a3af115ea48da20b33bfcebb2fe`  
		Last Modified: Wed, 16 Dec 2026 04:59:54 GMT  
		Size: 1.8 KB (1844 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `jetty:12-jdk17-al2023-amazoncorretto` - unknown; unknown

```console
$ docker pull jetty@sha256:33ffd78babaf6dddf4782c30147da2b0b9591a1ec8aae271c9bffbbe506c128e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **8.9 MB (8921600 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1d3f796a1e7592c7291eeed7f7c470e625d5b07e7d76feec3ea9c60af11bf2b7`

```dockerfile
```

-	Layers:
	-	`sha256:60a0a3f58df7b20ad6ce09b89583616c6afe8897fee27530dcccab44ed30ec3a`  
		Last Modified: Wed, 16 Dec 2026 04:59:55 GMT  
		Size: 8.9 MB (8902771 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c15a998d3f585a897baefc9ceefccc6bbf35428668233c474dca8332b7660755`  
		Last Modified: Wed, 16 Dec 2026 04:59:54 GMT  
		Size: 18.8 KB (18829 bytes)  
		MIME: application/vnd.in-toto+json
