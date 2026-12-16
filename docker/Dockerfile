FROM fedora:45

RUN dnf clean all
RUN dnf update -y
RUN dnf install ImageMagick openjpeg-tools java-25-openjdk perl-Image-ExifTool less nano curl -y

ARG workdir=/binaryConverter

RUN mkdir -p /tmp/sharedArchiveReadable/systemOne
RUN mkdir -p /tmp/sharedArchiveReadable/alvin
RUN mkdir -p /tmp/sharedArchiveReadable/diva

WORKDIR ${workdir}

COPY /*.jar ${workdir}/
COPY /*.properties ${workdir}/properties/

CMD exec java -cp "properties/:/binaryConverter/*" \
se.uu.ub.cora.binaryconverter.BinaryConverter \
${coraBaseUrl} ${apptokenVerifierUrl} ${loginId} ${appToken} \
${rabbitMqHostName} ${rabbitMqPort} ${rabbitMqVirtualHost} ${rabbitMqQueueName} \
${fedoraOcflHome} ${fileStorageBasePath} \
> binaryconverter.log 2>&1