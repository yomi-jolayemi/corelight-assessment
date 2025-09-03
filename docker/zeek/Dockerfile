FROM zeek/zeek:latest

# Install Python and pip for ZKG
RUN apt update && apt install -y python3 python3-pip


RUN pip3 install --no-cache-dir --break-system-packages zkg


# Install MITRE BZAR package using ZKG
# RUN zkg install zeek/mitre/bzar
# RUN zkg install --force https://github.com/mitre-attack/bzar

RUN zkg autoconfig --force && \
    zkg install --force https://github.com/mitre-attack/bzar && \
    zkg list | grep -q 'mitre-attack/bzar'

# Verify BZAR installation
RUN zkg list | grep bzar

# Create log directory for sidecar sharing
RUN mkdir -p /zeek-logs/current

# Create a startup script that loads BZAR and writes JSON logs to /zeek-logs/current
RUN echo '#!/bin/bash\n\
echo "Starting Zeek with MITRE BZAR package..."\n\
echo "BZAR package status:"\n\
zkg list | grep bzar\n\
echo "Starting Zeek monitoring..."\n\
zeek -i eth0 -C -w /opt/zeek/logs/zeek.pcap \\\n\
  -e "redef Log::default_writer = Log::WRITER_ASCII;" \\\n\
  -e "redef Log::default_rotation_interval = 1 hr;" \\\n\
  -e "redef Log::default_rotation_postprocessor_cmd = \"gzip\";" \\\n\
  -e "@load packages"\n\
' > /start-zeek.sh && chmod +x /start-zeek.sh
#   -e "@load zeek/mitre-attack/bzar"\n\
# Create log directory
RUN mkdir -p /opt/zeek/logs

# Expose port (Zeek control/cluster traffic, not strictly needed for standalone)
EXPOSE 47760/tcp

# Health check
HEALTHCHECK --interval=30s --timeout=10s --start-period=5s --retries=3 CMD zeek --version || exit 1

CMD ["/start-zeek.sh"]
