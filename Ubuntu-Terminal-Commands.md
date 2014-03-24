Directory Size

    du -hs /path/to/dir  # disk utility; humane readable, summary
    df -h                # free space of entire disk

Find and delete files older than 7 days

    find static/uploads/*.xlsx -mtime +7 -type f -exec rm -f {} \;