ARG JITSI_REPO=theun
ARG VMEETING_TAG
FROM ${JITSI_REPO}/base-java

LABEL org.opencontainers.image.title="Jitsi Gateway to SIP (jigasi)"
LABEL org.opencontainers.image.description="Server-side application that allows regular SIP clients to join conferences."
LABEL org.opencontainers.image.url="https://github.com/jitsi/jigasi"
LABEL org.opencontainers.image.source="https://github.com/jitsi/docker-jitsi-meet"
LABEL org.opencontainers.image.documentation="https://jitsi.github.io/handbook/"

ENV GOOGLE_APPLICATION_CREDENTIALS /config/key.json
ENV JIGASI_VERSION=1.1-329-g04ad08f-1

RUN \
	apt-dpkg-wrap apt-get update && \
	apt-dpkg-wrap apt-get install -y jigasi=${JIGASI_VERSION} jq && \
	apt-cleanup

# Jigasi sources changed by vmeeting-patches/jigasi.patch, built into the jar so a broken patch fails the build.
COPY vmeeting-patches/src/ /tmp/vmeeting-patches/
RUN \
	mkdir /tmp/vmeeting-patches-classes && \
	javac -nowarn --release 11 -cp "/usr/share/jigasi/jigasi.jar:/usr/share/jigasi/lib/*" \
		-d /tmp/vmeeting-patches-classes $(find /tmp/vmeeting-patches -name '*.java') && \
	jar uf /usr/share/jigasi/jigasi.jar -C /tmp/vmeeting-patches-classes . && \
	rm -rf /tmp/vmeeting-patches /tmp/vmeeting-patches-classes

COPY rootfs/ /

RUN chmod 755 /wait-for-it.sh

VOLUME ["/config", "/tmp/transcripts"]
