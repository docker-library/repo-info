## `jetty:12-jdk17-al2023-amazoncorretto`

```console
$ docker pull jetty@sha256:d56cee741c26bec8fd5d1b37a74ca992a80ea7abdfd4d197d023890db0b09b3c
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `jetty:12-jdk17-al2023-amazoncorretto` - linux; amd64

```console
$ docker pull jetty@sha256:f9b64a1e0c696fe231c1e320842e36eefde91f8f9e862d02813440870a790b7d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **290.7 MB (290662965 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:944635f5041d382355af19475852985f5e10c8de7454827c82fb547d24b5709a`
-	Entrypoint: `["\/docker-entrypoint.sh"]`
-	Default Command: `["java","-jar","\/usr\/local\/jetty\/start.jar"]`

```dockerfile
# Sat, 26 Dec 2026 23:04:55 GMT
COPY /rootfs/ / # buildkit
# Sat, 26 Dec 2026 23:04:55 GMT
CMD ["/bin/bash"]
# Sat, 26 Dec 2026 23:21:53 GMT
ARG version=17.0.21.1.2-1
# Sat, 26 Dec 2026 23:21:53 GMT
ARG resource_version=17.0.21.1.2
# Sat, 26 Dec 2026 23:21:53 GMT
ARG package_version=1
# Sat, 26 Dec 2026 23:21:53 GMT
# ARGS: version=17.0.21.1.2-1 resource_version=17.0.21.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-17-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-17-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 26 Dec 2026 23:21:53 GMT
ENV LANG=C.UTF-8
# Sat, 26 Dec 2026 23:21:53 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
# Sun, 27 Dec 2026 00:12:39 GMT
ENV JETTY_VERSION=12.1.16
# Sun, 27 Dec 2026 00:12:39 GMT
ENV JETTY_HOME=/usr/local/jetty
# Sun, 27 Dec 2026 00:12:39 GMT
ENV JETTY_BASE=/var/lib/jetty
# Sun, 27 Dec 2026 00:12:39 GMT
ENV TMPDIR=/tmp/jetty
# Sun, 27 Dec 2026 00:12:39 GMT
ENV PATH=/usr/local/jetty/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sun, 27 Dec 2026 00:12:39 GMT
ENV JETTY_TGZ_URL=https://repo1.maven.org/maven2/org/eclipse/jetty/jetty-home/12.1.16/jetty-home-12.1.16.tar.gz
# Sun, 27 Dec 2026 00:12:39 GMT
ENV JETTY_GPG_KEYS=AED5EE6C45D0FE8D5D1B164F27DED4BF6216DB8F 	2A684B57436A81FA8706B53C61C3351A438A3B7D 	5989BAF76217B843D66BE55B2D0E1FB8FE4B68B4 	B59B67FD7904984367F931800818D9D68FB67BAC 	BFBB21C246D7776836287A48A04E0C74ABB35FEA 	8B096546B1A8F02656B15D3B1677D141BCF3584D 	F254B35617DC255D9344BCFA873A8E86B4372146 	716EE302674CDBB2E660E1B44DB5EA09F2E3C800 	CD38A1DADA3413BE96DF547F3D146A4A1C58367E 	75DE085F73C1223260663C245663FB7A8FF7E348
# Sun, 27 Dec 2026 00:12:39 GMT
RUN set -xe ; 	mkdir -p $TMPDIR ; 	yum install -y shadow-utils tar xz gzip which && yum clean all ; 	command -v dnf && dnf swap -y gnupg2-minimal gnupg2-full && dnf clean all ; 	export GNUPGHOME=/jetty-keys ; 	mkdir -p "$GNUPGHOME" ; 	for key in $JETTY_GPG_KEYS; do 		gpg --batch --keyserver "hkps://keyserver.ubuntu.com" --recv-keys "$key"; 	done ; 	mkdir -p "$JETTY_HOME" ; 	cd $JETTY_HOME ; 	curl -SL "$JETTY_TGZ_URL" -o jetty.tar.gz ; 	curl -SL "$JETTY_TGZ_URL.asc" -o jetty.tar.gz.asc ; 	gpg --batch --verify jetty.tar.gz.asc jetty.tar.gz ; 	tar -xvf jetty.tar.gz --strip-components=1 ; 	sed -i '/jetty-logging/d' etc/jetty.conf ; 	mkdir -p "$JETTY_BASE" ; 	cd $JETTY_BASE ; 	case "$JETTY_VERSION" in 		"12."*) START_MODULES="server,http,ext,resources" ;; 		*) START_MODULES="server,http,deploy,ext,resources,jsp,jstl,websocket" ;; 	esac ; 	java -jar "$JETTY_HOME/start.jar" --create-startd 		--add-to-start="$START_MODULES" ; 	groupadd -r jetty && useradd -r -g jetty jetty ; 	chown -R jetty:jetty "$JETTY_HOME" "$JETTY_BASE" "$TMPDIR" ; 	usermod -d $JETTY_BASE jetty ; 	rm -rf /tmp/hsperfdata_root ; 	rm -fr $JETTY_HOME/jetty.tar.gz* ; 	rm -fr /jetty-keys $GNUPGHOME ; 	rm -rf /tmp/hsperfdata_root ; 	java -jar "$JETTY_HOME/start.jar" --list-config ; # buildkit
# Sun, 27 Dec 2026 00:12:39 GMT
WORKDIR /var/lib/jetty
# Sun, 27 Dec 2026 00:12:39 GMT
COPY docker-entrypoint.sh generate-jetty-start.sh / # buildkit
# Sun, 27 Dec 2026 00:12:39 GMT
USER jetty
# Sun, 27 Dec 2026 00:12:39 GMT
EXPOSE map[8080/tcp:{}]
# Sun, 27 Dec 2026 00:12:39 GMT
ENTRYPOINT ["/docker-entrypoint.sh"]
# Sun, 27 Dec 2026 00:12:39 GMT
CMD ["java" "-jar" "/usr/local/jetty/start.jar"]
```

-	Layers:
	-	`sha256:eec942b454286701589dac3735e1f5021c46c7af2c24c0116d5cc4fe98400ebc`  
		Last Modified: Sun, 20 Dec 2026 02:22:09 GMT  
		Size: 54.6 MB (54648153 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d29f0413b14d5ae891aa38421b72ebf47e8824b1d52d440f835feea844a5731f`  
		Last Modified: Sat, 26 Dec 2026 23:22:35 GMT  
		Size: 157.4 MB (157429536 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cca2a4af44918745542e13e2e54ef9b47fab46f2aa7fadbcd10bf470e5475cb7`  
		Last Modified: Sun, 27 Dec 2026 00:13:20 GMT  
		Size: 78.6 MB (78583402 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:172c19b011591116f1c2f3829f09348368a873022c203c7de65ccb770980752a`  
		Last Modified: Sun, 27 Dec 2026 00:13:17 GMT  
		Size: 1.8 KB (1842 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `jetty:12-jdk17-al2023-amazoncorretto` - unknown; unknown

```console
$ docker pull jetty@sha256:1665a47c59f811ad5c4886639d3b1532406772b237ac2f4d415cd4f2a1719632
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **8.9 MB (8922507 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:052063946cf81bff7b79dfdabaa20d25fb5f9de89229d150202c7f71aa83a043`

```dockerfile
```

-	Layers:
	-	`sha256:1c71291020e5aef6e41626f8d9d5bca2bcf655da2b1108b24c8eb653d69d9292`  
		Last Modified: Sun, 27 Dec 2026 00:13:18 GMT  
		Size: 8.9 MB (8903806 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d89e3b97506ae1859a8bee357767c700945e4b80312034eca144f315d507e1b5`  
		Last Modified: Sun, 27 Dec 2026 00:13:18 GMT  
		Size: 18.7 KB (18701 bytes)  
		MIME: application/vnd.in-toto+json

### `jetty:12-jdk17-al2023-amazoncorretto` - linux; arm64 variant v8

```console
$ docker pull jetty@sha256:d5f22a4f653bf5e2a574c091447d65a98989ffec15bec34ae406352f38aac996
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **288.3 MB (288321163 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bfc76656ce7e7a6862b0020a54d252116b19ada1fa3d8b8e1b6a954f3284148b`
-	Entrypoint: `["\/docker-entrypoint.sh"]`
-	Default Command: `["java","-jar","\/usr\/local\/jetty\/start.jar"]`

```dockerfile
# Sat, 26 Dec 2026 23:07:12 GMT
COPY /rootfs/ / # buildkit
# Sat, 26 Dec 2026 23:07:12 GMT
CMD ["/bin/bash"]
# Sat, 26 Dec 2026 23:28:36 GMT
ARG version=17.0.21.1.2-1
# Sat, 26 Dec 2026 23:28:36 GMT
ARG resource_version=17.0.21.1.2
# Sat, 26 Dec 2026 23:28:36 GMT
ARG package_version=1
# Sat, 26 Dec 2026 23:28:36 GMT
# ARGS: version=17.0.21.1.2-1 resource_version=17.0.21.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-17-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-17-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 26 Dec 2026 23:28:36 GMT
ENV LANG=C.UTF-8
# Sat, 26 Dec 2026 23:28:36 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
# Sun, 27 Dec 2026 00:12:46 GMT
ENV JETTY_VERSION=12.1.16
# Sun, 27 Dec 2026 00:12:46 GMT
ENV JETTY_HOME=/usr/local/jetty
# Sun, 27 Dec 2026 00:12:46 GMT
ENV JETTY_BASE=/var/lib/jetty
# Sun, 27 Dec 2026 00:12:46 GMT
ENV TMPDIR=/tmp/jetty
# Sun, 27 Dec 2026 00:12:46 GMT
ENV PATH=/usr/local/jetty/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sun, 27 Dec 2026 00:12:46 GMT
ENV JETTY_TGZ_URL=https://repo1.maven.org/maven2/org/eclipse/jetty/jetty-home/12.1.16/jetty-home-12.1.16.tar.gz
# Sun, 27 Dec 2026 00:12:46 GMT
ENV JETTY_GPG_KEYS=AED5EE6C45D0FE8D5D1B164F27DED4BF6216DB8F 	2A684B57436A81FA8706B53C61C3351A438A3B7D 	5989BAF76217B843D66BE55B2D0E1FB8FE4B68B4 	B59B67FD7904984367F931800818D9D68FB67BAC 	BFBB21C246D7776836287A48A04E0C74ABB35FEA 	8B096546B1A8F02656B15D3B1677D141BCF3584D 	F254B35617DC255D9344BCFA873A8E86B4372146 	716EE302674CDBB2E660E1B44DB5EA09F2E3C800 	CD38A1DADA3413BE96DF547F3D146A4A1C58367E 	75DE085F73C1223260663C245663FB7A8FF7E348
# Sun, 27 Dec 2026 00:12:46 GMT
RUN set -xe ; 	mkdir -p $TMPDIR ; 	yum install -y shadow-utils tar xz gzip which && yum clean all ; 	command -v dnf && dnf swap -y gnupg2-minimal gnupg2-full && dnf clean all ; 	export GNUPGHOME=/jetty-keys ; 	mkdir -p "$GNUPGHOME" ; 	for key in $JETTY_GPG_KEYS; do 		gpg --batch --keyserver "hkps://keyserver.ubuntu.com" --recv-keys "$key"; 	done ; 	mkdir -p "$JETTY_HOME" ; 	cd $JETTY_HOME ; 	curl -SL "$JETTY_TGZ_URL" -o jetty.tar.gz ; 	curl -SL "$JETTY_TGZ_URL.asc" -o jetty.tar.gz.asc ; 	gpg --batch --verify jetty.tar.gz.asc jetty.tar.gz ; 	tar -xvf jetty.tar.gz --strip-components=1 ; 	sed -i '/jetty-logging/d' etc/jetty.conf ; 	mkdir -p "$JETTY_BASE" ; 	cd $JETTY_BASE ; 	case "$JETTY_VERSION" in 		"12."*) START_MODULES="server,http,ext,resources" ;; 		*) START_MODULES="server,http,deploy,ext,resources,jsp,jstl,websocket" ;; 	esac ; 	java -jar "$JETTY_HOME/start.jar" --create-startd 		--add-to-start="$START_MODULES" ; 	groupadd -r jetty && useradd -r -g jetty jetty ; 	chown -R jetty:jetty "$JETTY_HOME" "$JETTY_BASE" "$TMPDIR" ; 	usermod -d $JETTY_BASE jetty ; 	rm -rf /tmp/hsperfdata_root ; 	rm -fr $JETTY_HOME/jetty.tar.gz* ; 	rm -fr /jetty-keys $GNUPGHOME ; 	rm -rf /tmp/hsperfdata_root ; 	java -jar "$JETTY_HOME/start.jar" --list-config ; # buildkit
# Sun, 27 Dec 2026 00:12:46 GMT
WORKDIR /var/lib/jetty
# Sun, 27 Dec 2026 00:12:46 GMT
COPY docker-entrypoint.sh generate-jetty-start.sh / # buildkit
# Sun, 27 Dec 2026 00:12:46 GMT
USER jetty
# Sun, 27 Dec 2026 00:12:46 GMT
EXPOSE map[8080/tcp:{}]
# Sun, 27 Dec 2026 00:12:46 GMT
ENTRYPOINT ["/docker-entrypoint.sh"]
# Sun, 27 Dec 2026 00:12:46 GMT
CMD ["java" "-jar" "/usr/local/jetty/start.jar"]
```

-	Layers:
	-	`sha256:d0937867755f7d1ccdb57de32bd31f652e79822c8234f0119b59bf4560549fe7`  
		Last Modified: Sun, 20 Dec 2026 02:22:09 GMT  
		Size: 53.5 MB (53511626 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9399d44d5d67ed691d8a2b98b65d8d3c70f6282fcd8cc83c45f881fc5cb357b6`  
		Last Modified: Sat, 26 Dec 2026 23:29:24 GMT  
		Size: 156.3 MB (156293533 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a6cba9eb50b342573ec309e88bb6fd4988ba5acf9fa1fdaeb037658c3fc5c1ea`  
		Last Modified: Sun, 27 Dec 2026 00:13:32 GMT  
		Size: 78.5 MB (78514128 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c4f575e311b10d8b51ae16b1c5b8bf8eea9704a56a9075033ae4c8b8ac1ec147`  
		Last Modified: Sun, 27 Dec 2026 00:13:30 GMT  
		Size: 1.8 KB (1844 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `jetty:12-jdk17-al2023-amazoncorretto` - unknown; unknown

```console
$ docker pull jetty@sha256:921eea2d6663263f90642a7238476e5592be5979a3e88b0f2b14035888f1bf5a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **8.9 MB (8921601 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2c8842c7106a285ffdffda18fd4067dd6c29cf098c80dbf824bd7b448c15eaef`

```dockerfile
```

-	Layers:
	-	`sha256:df0de0f9576535e46ac6307cbac7c9ced41c549211078b96959d8b72425aa1b7`  
		Last Modified: Sun, 27 Dec 2026 00:13:30 GMT  
		Size: 8.9 MB (8902773 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b76c9aa65c3a0bceea938105a4c3e5744e64ec646980935cb0260161c1b45ea2`  
		Last Modified: Sun, 27 Dec 2026 00:13:30 GMT  
		Size: 18.8 KB (18828 bytes)  
		MIME: application/vnd.in-toto+json
