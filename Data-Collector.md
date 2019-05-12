**IMPORTANT: This page is being updated and the content might not be 100% correct.**

# Enable Data Collector

Data collector is useful if you want to store the snapshot and inference results for data analysis.

Steps to enable data collector:

1. Set the storage directory path in config.js

    ```
    config.storageDirPath = '<data-storage-dirpath>';
    ```

1. Modify `berrynet-manager` (in `/usr/local/bin`)

    ```
    ...
    start | stop | status)
        sudo systemctl $1 \
            ...
            # add the line below
            data_collector.service
        ;;
    log)
        ...
        # add the line below
        sudo journalctl -x --no-pager -u data_collector.service
        ;;
    ```

1. Restart BerryNet

    ```
    $ berrynet-manager stop
    $ berrynet-manager start
    ```