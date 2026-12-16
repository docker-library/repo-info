## `jetty:12-jdk21-al2023-amazoncorretto`

```console
$ docker pull jetty@sha256:7a6c7081218b2737e04ae305b4cc3ffee9d6ec84227e94f468433fe83ca223c6
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `jetty:12-jdk21-al2023-amazoncorretto` - linux; amd64

```console
$ docker pull jetty@sha256:27b146890ccc8f3c6d9a87dc5fa4e6ff56f7325a63aaef746abdddb333c65ccb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **303.9 MB (303944902 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d2b2715e03879ebcf8a35b5547da12e87be99c88405078956252e2ead411beb4`
-	Entrypoint: `["\/docker-entrypoint.sh"]`
-	Default Command: `["java","-jar","\/usr\/local\/jetty\/start.jar"]`

```dockerfile
# Wed, 16 Dec 2026 02:11:31 GMT
COPY /rootfs/ / # buildkit
# Wed, 16 Dec 2026 02:11:31 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 03:22:41 GMT
ARG version=21.0.13.1.2-1
# Wed, 16 Dec 2026 03:22:41 GMT
ARG resource_version=21.0.13.1.2
# Wed, 16 Dec 2026 03:22:41 GMT
ARG package_version=1
# Wed, 16 Dec 2026 03:22:41 GMT
# ARGS: version=21.0.13.1.2-1 resource_version=21.0.13.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-21-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-21-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 16 Dec 2026 03:22:41 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 03:22:41 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-21-amazon-corretto
# Wed, 16 Dec 2026 04:37:55 GMT
ENV JETTY_VERSION=12.1.16
# Wed, 16 Dec 2026 04:37:55 GMT
ENV JETTY_HOME=/usr/local/jetty
# Wed, 16 Dec 2026 04:37:55 GMT
ENV JETTY_BASE=/var/lib/jetty
# Wed, 16 Dec 2026 04:37:55 GMT
ENV TMPDIR=/tmp/jetty
# Wed, 16 Dec 2026 04:37:55 GMT
ENV PATH=/usr/local/jetty/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 16 Dec 2026 04:37:55 GMT
ENV JETTY_TGZ_URL=https://repo1.maven.org/maven2/org/eclipse/jetty/jetty-home/12.1.16/jetty-home-12.1.16.tar.gz
# Wed, 16 Dec 2026 04:37:55 GMT
ENV JETTY_GPG_KEYS=AED5EE6C45D0FE8D5D1B164F27DED4BF6216DB8F 	2A684B57436A81FA8706B53C61C3351A438A3B7D 	5989BAF76217B843D66BE55B2D0E1FB8FE4B68B4 	B59B67FD7904984367F931800818D9D68FB67BAC 	BFBB21C246D7776836287A48A04E0C74ABB35FEA 	8B096546B1A8F02656B15D3B1677D141BCF3584D 	F254B35617DC255D9344BCFA873A8E86B4372146 	716EE302674CDBB2E660E1B44DB5EA09F2E3C800 	CD38A1DADA3413BE96DF547F3D146A4A1C58367E 	75DE085F73C1223260663C245663FB7A8FF7E348
# Wed, 16 Dec 2026 04:37:55 GMT
RUN set -xe ; 	mkdir -p $TMPDIR ; 	yum install -y shadow-utils tar xz gzip which && yum clean all ; 	command -v dnf && dnf swap -y gnupg2-minimal gnupg2-full && dnf clean all ; 	export GNUPGHOME=/jetty-keys ; 	mkdir -p "$GNUPGHOME" ; 	for key in $JETTY_GPG_KEYS; do 		gpg --batch --keyserver "hkps://keyserver.ubuntu.com" --recv-keys "$key"; 	done ; 	mkdir -p "$JETTY_HOME" ; 	cd $JETTY_HOME ; 	curl -SL "$JETTY_TGZ_URL" -o jetty.tar.gz ; 	curl -SL "$JETTY_TGZ_URL.asc" -o jetty.tar.gz.asc ; 	gpg --batch --verify jetty.tar.gz.asc jetty.tar.gz ; 	tar -xvf jetty.tar.gz --strip-components=1 ; 	sed -i '/jetty-logging/d' etc/jetty.conf ; 	mkdir -p "$JETTY_BASE" ; 	cd $JETTY_BASE ; 	case "$JETTY_VERSION" in 		"12."*) START_MODULES="server,http,ext,resources" ;; 		*) START_MODULES="server,http,deploy,ext,resources,jsp,jstl,websocket" ;; 	esac ; 	java -jar "$JETTY_HOME/start.jar" --create-startd 		--add-to-start="$START_MODULES" ; 	groupadd -r jetty && useradd -r -g jetty jetty ; 	chown -R jetty:jetty "$JETTY_HOME" "$JETTY_BASE" "$TMPDIR" ; 	usermod -d $JETTY_BASE jetty ; 	rm -rf /tmp/hsperfdata_root ; 	rm -fr $JETTY_HOME/jetty.tar.gz* ; 	rm -fr /jetty-keys $GNUPGHOME ; 	rm -rf /tmp/hsperfdata_root ; 	java -jar "$JETTY_HOME/start.jar" --list-config ; # buildkit
# Wed, 16 Dec 2026 04:37:55 GMT
WORKDIR /var/lib/jetty
# Wed, 16 Dec 2026 04:37:55 GMT
COPY docker-entrypoint.sh generate-jetty-start.sh / # buildkit
# Wed, 16 Dec 2026 04:37:55 GMT
USER jetty
# Wed, 16 Dec 2026 04:37:55 GMT
EXPOSE map[8080/tcp:{}]
# Wed, 16 Dec 2026 04:37:55 GMT
ENTRYPOINT ["/docker-entrypoint.sh"]
# Wed, 16 Dec 2026 04:37:55 GMT
CMD ["java" "-jar" "/usr/local/jetty/start.jar"]
```

-	Layers:
	-	`sha256:a7caf38424348cf245e3eb239b4cd9aa80cb046ecc56de494cc9790864795cfe`  
		Last Modified: Thu, 10 Dec 2026 00:07:06 GMT  
		Size: 54.6 MB (54623891 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ab8bbe9a53dc23605afaa6d9dfdfa5ec5fac81455f0ffa4aff70f231d72750a0`  
		Last Modified: Wed, 16 Dec 2026 03:23:30 GMT  
		Size: 170.7 MB (170740720 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6bb866a24350914a6976a076715e11e75ce4460b0fe893302629eef57b92333e`  
		Last Modified: Wed, 16 Dec 2026 04:38:34 GMT  
		Size: 78.6 MB (78578414 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:270dbff887ceb33071fefe9373d9941a61e5a85c3d28847cc70f02ef04c7309f`  
		Last Modified: Wed, 16 Dec 2026 04:38:32 GMT  
		Size: 1.8 KB (1845 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `jetty:12-jdk21-al2023-amazoncorretto` - unknown; unknown

```console
$ docker pull jetty@sha256:c7322802ef00428a796e24b832fc1f55fa49077b474e4c4d4cc6e59d2a01e1e4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **8.9 MB (8924931 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5be364487644f6c2d2c6722686bf7f6eee9eb12947027a466578f917cb12af37`

```dockerfile
```

-	Layers:
	-	`sha256:d5311d5bf17aaf3bb29503d0e17c5dda94869329219fcac7c5fa3cca9356ba1f`  
		Last Modified: Wed, 16 Dec 2026 04:38:33 GMT  
		Size: 8.9 MB (8906230 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e992384dcc769603128e0fd1d7df0eb329d8f43a9aaa12cf50fa58ef1532bc50`  
		Last Modified: Wed, 16 Dec 2026 04:38:32 GMT  
		Size: 18.7 KB (18701 bytes)  
		MIME: application/vnd.in-toto+json

### `jetty:12-jdk21-al2023-amazoncorretto` - linux; arm64 variant v8

```console
$ docker pull jetty@sha256:00fc4c9153eb7a7d73dddc34d88b2020456cc03c2bc1c9a118ac158247d0fa13
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **301.0 MB (301033202 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:62c48105dc8e4574f2052219a2b69ce7414f7cc1191487dc54dce7d825ec543b`
-	Entrypoint: `["\/docker-entrypoint.sh"]`
-	Default Command: `["java","-jar","\/usr\/local\/jetty\/start.jar"]`

```dockerfile
# Wed, 16 Dec 2026 02:11:27 GMT
COPY /rootfs/ / # buildkit
# Wed, 16 Dec 2026 02:11:27 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 03:52:25 GMT
ARG version=21.0.13.1.2-1
# Wed, 16 Dec 2026 03:52:25 GMT
ARG resource_version=21.0.13.1.2
# Wed, 16 Dec 2026 03:52:25 GMT
ARG package_version=1
# Wed, 16 Dec 2026 03:52:25 GMT
# ARGS: version=21.0.13.1.2-1 resource_version=21.0.13.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-21-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-21-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 16 Dec 2026 03:52:25 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 03:52:25 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-21-amazon-corretto
# Wed, 16 Dec 2026 04:57:38 GMT
ENV JETTY_VERSION=12.1.16
# Wed, 16 Dec 2026 04:57:38 GMT
ENV JETTY_HOME=/usr/local/jetty
# Wed, 16 Dec 2026 04:57:38 GMT
ENV JETTY_BASE=/var/lib/jetty
# Wed, 16 Dec 2026 04:57:38 GMT
ENV TMPDIR=/tmp/jetty
# Wed, 16 Dec 2026 04:57:38 GMT
ENV PATH=/usr/local/jetty/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 16 Dec 2026 04:57:38 GMT
ENV JETTY_TGZ_URL=https://repo1.maven.org/maven2/org/eclipse/jetty/jetty-home/12.1.16/jetty-home-12.1.16.tar.gz
# Wed, 16 Dec 2026 04:57:38 GMT
ENV JETTY_GPG_KEYS=AED5EE6C45D0FE8D5D1B164F27DED4BF6216DB8F 	2A684B57436A81FA8706B53C61C3351A438A3B7D 	5989BAF76217B843D66BE55B2D0E1FB8FE4B68B4 	B59B67FD7904984367F931800818D9D68FB67BAC 	BFBB21C246D7776836287A48A04E0C74ABB35FEA 	8B096546B1A8F02656B15D3B1677D141BCF3584D 	F254B35617DC255D9344BCFA873A8E86B4372146 	716EE302674CDBB2E660E1B44DB5EA09F2E3C800 	CD38A1DADA3413BE96DF547F3D146A4A1C58367E 	75DE085F73C1223260663C245663FB7A8FF7E348
# Wed, 16 Dec 2026 04:57:38 GMT
RUN set -xe ; 	mkdir -p $TMPDIR ; 	yum install -y shadow-utils tar xz gzip which && yum clean all ; 	command -v dnf && dnf swap -y gnupg2-minimal gnupg2-full && dnf clean all ; 	export GNUPGHOME=/jetty-keys ; 	mkdir -p "$GNUPGHOME" ; 	for key in $JETTY_GPG_KEYS; do 		gpg --batch --keyserver "hkps://keyserver.ubuntu.com" --recv-keys "$key"; 	done ; 	mkdir -p "$JETTY_HOME" ; 	cd $JETTY_HOME ; 	curl -SL "$JETTY_TGZ_URL" -o jetty.tar.gz ; 	curl -SL "$JETTY_TGZ_URL.asc" -o jetty.tar.gz.asc ; 	gpg --batch --verify jetty.tar.gz.asc jetty.tar.gz ; 	tar -xvf jetty.tar.gz --strip-components=1 ; 	sed -i '/jetty-logging/d' etc/jetty.conf ; 	mkdir -p "$JETTY_BASE" ; 	cd $JETTY_BASE ; 	case "$JETTY_VERSION" in 		"12."*) START_MODULES="server,http,ext,resources" ;; 		*) START_MODULES="server,http,deploy,ext,resources,jsp,jstl,websocket" ;; 	esac ; 	java -jar "$JETTY_HOME/start.jar" --create-startd 		--add-to-start="$START_MODULES" ; 	groupadd -r jetty && useradd -r -g jetty jetty ; 	chown -R jetty:jetty "$JETTY_HOME" "$JETTY_BASE" "$TMPDIR" ; 	usermod -d $JETTY_BASE jetty ; 	rm -rf /tmp/hsperfdata_root ; 	rm -fr $JETTY_HOME/jetty.tar.gz* ; 	rm -fr /jetty-keys $GNUPGHOME ; 	rm -rf /tmp/hsperfdata_root ; 	java -jar "$JETTY_HOME/start.jar" --list-config ; # buildkit
# Wed, 16 Dec 2026 04:57:38 GMT
WORKDIR /var/lib/jetty
# Wed, 16 Dec 2026 04:57:38 GMT
COPY docker-entrypoint.sh generate-jetty-start.sh / # buildkit
# Wed, 16 Dec 2026 04:57:38 GMT
USER jetty
# Wed, 16 Dec 2026 04:57:38 GMT
EXPOSE map[8080/tcp:{}]
# Wed, 16 Dec 2026 04:57:38 GMT
ENTRYPOINT ["/docker-entrypoint.sh"]
# Wed, 16 Dec 2026 04:57:38 GMT
CMD ["java" "-jar" "/usr/local/jetty/start.jar"]
```

-	Layers:
	-	`sha256:00016ca5cecd76d13bbe45e08bca94fa0a7be70b29a34441c17287d12f60e84a`  
		Last Modified: Thu, 10 Dec 2026 01:06:54 GMT  
		Size: 53.5 MB (53487794 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:de99809ed728c6414197b9ac333788fefa7757cf211dc10fc64bcdb0132af36a`  
		Last Modified: Wed, 16 Dec 2026 03:53:20 GMT  
		Size: 169.0 MB (169032857 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:750c5fe3409af64fea8f3112d3228fc307eef19fa1cc9ddb6d203d9bd6f19ef1`  
		Last Modified: Wed, 16 Dec 2026 04:58:27 GMT  
		Size: 78.5 MB (78510675 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8398e0d4786b2616d641e41f4e465ad74503a324a540d987eb2d254453b3aa1b`  
		Last Modified: Wed, 16 Dec 2026 04:58:25 GMT  
		Size: 1.8 KB (1844 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `jetty:12-jdk21-al2023-amazoncorretto` - unknown; unknown

```console
$ docker pull jetty@sha256:35a9160bfcf9cea1a36d6a374cd494eb49be09cac7412e8285147a22f623bcd4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **8.9 MB (8924029 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:590eeb370f8e0d01af8750dcbbe1bb7102f558fa394fff33b4c40edfd0529810`

```dockerfile
```

-	Layers:
	-	`sha256:b85a691d67d9d6b795788680d5d20e9f20a33986c0bd32e8f588cd9d7f9e9037`  
		Last Modified: Wed, 16 Dec 2026 04:58:25 GMT  
		Size: 8.9 MB (8905200 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f8830eb12fe9d05fa2a9cd416a81b1791fc03683620080f3253befb779c7154f`  
		Last Modified: Wed, 16 Dec 2026 04:58:24 GMT  
		Size: 18.8 KB (18829 bytes)  
		MIME: application/vnd.in-toto+json
