## `mysql:8-oraclelinux9`

```console
$ docker pull mysql@sha256:32e5836cf9530d670b55a27114f647c7d6bca27efacb87b47f83b41e7362c378
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mysql:8-oraclelinux9` - linux; amd64

```console
$ docker pull mysql@sha256:d749cff259216c79bc22f77d1f1cbbe8a4673cfa22d9ad810fa4119b03e183e1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **231.0 MB (230992178 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1e675fcd2f5817c01d4f8ec4546d34b4508fe7462e333a93ee9a79ef252e9280`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 07 Dec 2026 22:32:20 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Mon, 07 Dec 2026 22:32:20 GMT
CMD ["/bin/bash"]
# Mon, 07 Dec 2026 23:09:21 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 07 Dec 2026 23:09:23 GMT
ENV GOSU_VERSION=1.19
# Mon, 07 Dec 2026 23:09:23 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 07 Dec 2026 23:10:04 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 07 Dec 2026 23:10:05 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 07 Dec 2026 23:10:05 GMT
ENV MYSQL_MAJOR=8.4
# Mon, 07 Dec 2026 23:10:05 GMT
ENV MYSQL_VERSION=8.4.13.1-1.el9
# Mon, 07 Dec 2026 23:10:05 GMT
RUN set -eu; 	{ 		echo '[mysql8.4-server-minimal]'; 		echo 'name=MySQL 8.4 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-8.4-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 07 Dec 2026 23:10:48 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 07 Dec 2026 23:10:48 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-8.4-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 07 Dec 2026 23:10:48 GMT
ENV MYSQL_SHELL_VERSION=8.4.10-1.el9
# Mon, 07 Dec 2026 23:11:39 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 07 Dec 2026 23:11:39 GMT
VOLUME [/var/lib/mysql]
# Mon, 07 Dec 2026 23:11:39 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 07 Dec 2026 23:11:39 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 07 Dec 2026 23:11:39 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 07 Dec 2026 23:11:39 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:4a474cbbca80fa79ddefce1764b3aa5f49f1e6c350252e3391087ea4257b587a`  
		Last Modified: Mon, 07 Dec 2026 22:32:31 GMT  
		Size: 40.0 MB (39951927 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8acca03bca5293ea0957c031c883653f95727536d444e904ca2568556d9e5401`  
		Last Modified: Mon, 07 Dec 2026 23:12:07 GMT  
		Size: 883.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:32785181df9461981ce099cffd68d3f06fab4b5e8a826b58efe94992b1d143f3`  
		Last Modified: Mon, 07 Dec 2026 23:12:07 GMT  
		Size: 783.6 KB (783563 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:856508f7edef61df9a18d548e18f9e0f8d90ad06294d4a3c6323a37a6f492faa`  
		Last Modified: Mon, 07 Dec 2026 23:12:07 GMT  
		Size: 6.2 MB (6183800 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:51bf5a4ee33965fa99ed0686fde98774c055dba2d965aed1138f04022adfc86b`  
		Last Modified: Mon, 07 Dec 2026 23:12:07 GMT  
		Size: 2.6 KB (2604 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:14ebe452d8f48fc8ba071f787a001ecfec6875ece031c5cad2042b849d69d1f0`  
		Last Modified: Mon, 07 Dec 2026 23:12:08 GMT  
		Size: 335.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ab3fdfa7a22581d115a90ea497bb109057641d0547c8f6acba68a13269a1ea73`  
		Last Modified: Mon, 07 Dec 2026 23:12:09 GMT  
		Size: 51.7 MB (51666298 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3eb24cccd94922b8b1f33b974cfefafc731456ab2d2bd0e6a1673edd81778a38`  
		Last Modified: Mon, 07 Dec 2026 23:12:08 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:37f7c69a0814724f8315d6bc35fee13984282f2cbebbbd5e089cd53a79908fee`  
		Last Modified: Mon, 07 Dec 2026 23:12:12 GMT  
		Size: 132.4 MB (132397222 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:70d17fb929f0c1f4108384d7958e93e3cf90bd25d14208d9b21b26e58427cf7b`  
		Last Modified: Mon, 07 Dec 2026 23:12:09 GMT  
		Size: 5.2 KB (5226 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:8-oraclelinux9` - unknown; unknown

```console
$ docker pull mysql@sha256:b9daa9a53a406674f370803d25f7945f0d0bfdc1b432f459796686e907618018
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.7 MB (15728625 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6db3d533d22de30f29927546fef7725fd76fe6b6b0385d4d49d4c8fa767ee391`

```dockerfile
```

-	Layers:
	-	`sha256:f033f85e7a0a635d7af37cb68a349db77aa93fd8883c8a3a21a7e02ccb3d3d15`  
		Last Modified: Mon, 07 Dec 2026 23:12:07 GMT  
		Size: 15.7 MB (15694365 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1b7c5ae040d1ade697db3451b16bfce5ee11c44b7b5ea86158f247d340713141`  
		Last Modified: Mon, 07 Dec 2026 23:12:07 GMT  
		Size: 34.3 KB (34260 bytes)  
		MIME: application/vnd.in-toto+json

### `mysql:8-oraclelinux9` - linux; arm64 variant v8

```console
$ docker pull mysql@sha256:2873e8d2292fdea6a376f8abb7b09ec40f9b9a89ceb670c5a876402f74b0e61a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **225.7 MB (225651968 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:590434b762074df697911938e0af62bcc7934bd59fd54f0436cf5154856625d5`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mysqld"]`

```dockerfile
# Mon, 07 Dec 2026 22:32:08 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Mon, 07 Dec 2026 22:32:08 GMT
CMD ["/bin/bash"]
# Mon, 07 Dec 2026 23:09:03 GMT
RUN set -eux; 	groupadd --system --gid 999 mysql; 	useradd --system --uid 999 --gid 999 --home-dir /var/lib/mysql --no-create-home mysql # buildkit
# Mon, 07 Dec 2026 23:09:05 GMT
ENV GOSU_VERSION=1.19
# Mon, 07 Dec 2026 23:09:05 GMT
RUN set -eux; 	arch="$(uname -m)"; 	case "$arch" in 		aarch64) gosuArch='arm64' ;; 		x86_64) gosuArch='amd64' ;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 	curl -fL -o /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch.asc"; 	curl -fL -o /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$gosuArch"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 07 Dec 2026 23:09:50 GMT
RUN set -eux; 	microdnf install -y 		bzip2 		gzip 		openssl 		xz 		zstd 		findutils 	; 	microdnf clean all # buildkit
# Mon, 07 Dec 2026 23:09:51 GMT
RUN set -eux; 	key='BCA4 3417 C3B4 85DD 128E C6D4 B7B3 B788 A8D3 785C'; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /etc/pki/rpm-gpg/RPM-GPG-KEY-mysql; 	rm -rf "$GNUPGHOME" # buildkit
# Mon, 07 Dec 2026 23:09:51 GMT
ENV MYSQL_MAJOR=8.4
# Mon, 07 Dec 2026 23:09:51 GMT
ENV MYSQL_VERSION=8.4.13.1-1.el9
# Mon, 07 Dec 2026 23:09:51 GMT
RUN set -eu; 	{ 		echo '[mysql8.4-server-minimal]'; 		echo 'name=MySQL 8.4 Server Minimal'; 		echo 'enabled=1'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-8.4-community/docker/el/9/$basearch/'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-minimal.repo # buildkit
# Mon, 07 Dec 2026 23:10:38 GMT
RUN set -eux; 	microdnf install -y "mysql-community-server-minimal-$MYSQL_VERSION"; 	microdnf clean all; 	grep -F 'socket=/var/lib/mysql/mysql.sock' /etc/my.cnf; 	sed -i 's!^socket=.*!socket=/var/run/mysqld/mysqld.sock!' /etc/my.cnf; 	grep -F 'socket=/var/run/mysqld/mysqld.sock' /etc/my.cnf; 	{ echo '[client]'; echo 'socket=/var/run/mysqld/mysqld.sock'; } >> /etc/my.cnf; 		! grep -F '!includedir' /etc/my.cnf; 	{ echo; echo '!includedir /etc/mysql/conf.d/'; } >> /etc/my.cnf; 	mkdir -p /etc/mysql/conf.d; 	mkdir -p /var/lib/mysql /var/run/mysqld; 	chown mysql:mysql /var/lib/mysql /var/run/mysqld; 	chmod 1777 /var/lib/mysql /var/run/mysqld; 		mkdir /docker-entrypoint-initdb.d; 		mysqld --version; 	mysql --version # buildkit
# Mon, 07 Dec 2026 23:10:38 GMT
RUN set -eu; 	{ 		echo '[mysql-tools-community]'; 		echo 'name=MySQL Tools Community'; 		echo 'baseurl=https://repo.mysql.com/yum/mysql-tools-8.4-community/el/9/$basearch/'; 		echo 'enabled=1'; 		echo 'gpgcheck=1'; 		echo 'gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql'; 		echo 'module_hotfixes=true'; 	} | tee /etc/yum.repos.d/mysql-community-tools.repo # buildkit
# Mon, 07 Dec 2026 23:10:38 GMT
ENV MYSQL_SHELL_VERSION=8.4.10-1.el9
# Mon, 07 Dec 2026 23:11:38 GMT
RUN set -eux; 	microdnf install -y "mysql-shell-$MYSQL_SHELL_VERSION"; 	microdnf clean all; 		mysqlsh --version # buildkit
# Mon, 07 Dec 2026 23:11:38 GMT
VOLUME [/var/lib/mysql]
# Mon, 07 Dec 2026 23:11:38 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 07 Dec 2026 23:11:38 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 07 Dec 2026 23:11:38 GMT
EXPOSE map[3306/tcp:{} 33060/tcp:{}]
# Mon, 07 Dec 2026 23:11:38 GMT
CMD ["mysqld"]
```

-	Layers:
	-	`sha256:62f85b6755ec6f13c7895593591da9fd105b2a1fa3b8bae8ca76285a6db9475d`  
		Last Modified: Mon, 07 Dec 2026 22:32:19 GMT  
		Size: 38.5 MB (38487528 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:19c28ffec4b7070ccd54c86c00683b980565f5214eb6fbc906c8b6de3bf96574`  
		Last Modified: Mon, 07 Dec 2026 23:12:08 GMT  
		Size: 885.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b9d9a06fbd5893374ce5780f1f6382ceed02cae3e3e97f882459b1151103c3c4`  
		Last Modified: Mon, 07 Dec 2026 23:12:09 GMT  
		Size: 737.5 KB (737527 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:370046d26e90165bd503b3c0e0c9aa56545700fd593b44dcc611a22c8e7d97fe`  
		Last Modified: Mon, 07 Dec 2026 23:12:09 GMT  
		Size: 5.8 MB (5801127 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:57576769ad82642bf57825ca1ed364bd945dabbb9f8aa1e76d66125e9894a173`  
		Last Modified: Mon, 07 Dec 2026 23:12:09 GMT  
		Size: 2.6 KB (2607 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6741f19ceaf319293a21be7bb56d0ea65e64a4a9c9262297b3f047ae318cf687`  
		Last Modified: Mon, 07 Dec 2026 23:12:10 GMT  
		Size: 334.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6bb4d8f6f1e80f063e7826ad3b593b5ab3349ba7be5396670440ec497b6571ca`  
		Last Modified: Mon, 07 Dec 2026 23:12:11 GMT  
		Size: 49.8 MB (49847488 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cf6234d7ae870c2cf5b1361e485d284e567e1f265b861f5c50898240de8c274d`  
		Last Modified: Mon, 07 Dec 2026 23:12:10 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dcd66b131856a09d4a0694b076b349ea1e418595fd550460bee6edc4809038f0`  
		Last Modified: Mon, 07 Dec 2026 23:12:13 GMT  
		Size: 130.8 MB (130768928 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6572baaea33e866c5b6bd14e79319fe7e3d4d0f18545156f73db3d7e88853970`  
		Last Modified: Mon, 07 Dec 2026 23:12:11 GMT  
		Size: 5.2 KB (5224 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mysql:8-oraclelinux9` - unknown; unknown

```console
$ docker pull mysql@sha256:d1e1adccc2aedf0d1bdbbc25a128e59d07ae757ee5941e30de731072c9ee93e9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.7 MB (15727367 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5ea6ec8f73b57336b9a49476ba07a754decc79f6e4b7473aa12c5aec083bb902`

```dockerfile
```

-	Layers:
	-	`sha256:c9383031685a247e24da78fd26c3422bdc3efa73809cedfead28d7f385412685`  
		Last Modified: Mon, 07 Dec 2026 23:12:09 GMT  
		Size: 15.7 MB (15692801 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:de6d448ddaa39ba318a811b227867f1704d17e07014e5d219a2c4c2e1949b298`  
		Last Modified: Mon, 07 Dec 2026 23:12:09 GMT  
		Size: 34.6 KB (34566 bytes)  
		MIME: application/vnd.in-toto+json
