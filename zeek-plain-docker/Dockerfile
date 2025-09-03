FROM zeek/zeek:latest
# write logs to a shared volume, ignore bad checksums
ENTRYPOINT ["zeek","-C","-i","eth0","-e","redef Log::default_dir=\"/zeek-logs\";"]